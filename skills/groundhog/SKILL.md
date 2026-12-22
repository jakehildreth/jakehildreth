---
name: groundhog
description: "Daily audit of the user's agent conversations across omp, Crush, and GitHub Copilot CLI. Same sessions, same mistakes, every day — until the instructions learn. Summarizes conversations, recommends improvements to the user's global instructions (AGENTS.md / ~/.agents/instructions/), and lists conversations older than 3 days with KEEP/DELETE judgments. Maintains state so repeat runs only process new or resumed conversations. Use when the user asks to audit agent conversations, review agent history, or runs /groundhog."
---

Daily audit of every agent conversation, across all three agent tools the user runs:

- **omp**: the eval `archive` namespace (`project="*"`)
- **Crush**: SQLite at `<repo>/.crush/crush.db` per project plus `~/.crush/crush.db`; enumerate projects from `~/.local/share/crush/projects.json` (entries may be stale — verify each `data_dir` exists and re-check `~/Repos/<name>/.crush/crush.db` when a path has moved)
- **Copilot CLI**: `~/.copilot/session-state/*/events.jsonl` (JSONL of typed events; `workspace.yaml` in the same dir has the cwd and timestamps)

Scope: any conversation run from or about `~/Repos`, plus the daily GitHub Backlog sync automation runs wherever they live (their cwd is under `~/.copilot/chats/`). Ignore Claude, Codex, and any other agent.

State lives in this skill's directory:

- `state.json` — `{ "last_audit": "YYYY-MM-DD", "seen": { "omp": [...ids], "crush": [...ids], "copilot": [...ids] }, "approved_keep": [...ids] }`
- `log.md` — the running audit log, one dated section per run

## Process

### 1. Load state

Read `state.json`. Missing or unreadable → first run: audit everything and bootstrap `seen`. `approved_keep` missing → treat as empty.

### 2. Enumerate all conversations

- **omp**: `await archive.sessions({ project: "*", limit: 500, silent: true })`. Keep sessions whose project is `~/Repos` or below. Skip the session you are currently running in.
- **Crush**: for each live `crush.db`, `sqlite3 <db> "select id, title, created_at, updated_at from sessions"` (timestamps are unix seconds). Read `projects.json` first for the db list.
- **Copilot**: list `~/.copilot/session-state/`; for each dir record id, `workspace.yaml` cwd, and the newest mtime of `events.jsonl` / `workspace.yaml`. A session with no `events.jsonl` and zero checkpoints is an empty provisioning artifact — summarize as such without parsing.

Record each as `(agent, id, project, created, last_active, size)`.

### 3. Partition

`new = all − seen`. Also re-audit any `seen` conversation whose `last_active` is after `last_audit` (resumed across midnight) — merge new findings into its existing log entry rather than duplicating it.

### 4. Summarize new conversations

Delegate to parallel subagents, one per agent type with new sessions (skip types with none). Each subagent gets the session list with ids and locations, and returns per conversation:

- agent, project, id, dates, size
- 2–4 sentence summary: what the user wanted, what happened, outcome
- friction: misunderstandings, ignored instructions, wasted effort; what instruction would have prevented it
- KEEP / DELETE judgment with a one-line reason (value: decisions/rationale worth keeping vs. reproducible one-shot)

Summarization method per agent:

- **omp**: `await archive.transcript(id, { budget: 20000 })`, zoom with `turns`/`detail` only when needed. NEVER parse the session JSONL directly.
- **Crush**: `.schema messages` first, then extract text from the `parts` JSON column, ordered by `created_at`. Sample; do not read every message.
- **Copilot**: inspect the event schema first, then filter `events.jsonl` with jq/python for user messages, assistant messages, and tool errors. The backlog-sync automation sessions share one prompt — summarize them as ONE combined entry after reading 2–3 representative runs.

### 5. Instruction-improvement report

From the friction items across today's new summaries, propose concrete additions to the user's global instructions (`~/.agents/instructions/` or `~/AGENTS.md`). Rank by evidence. Cite the session that motivates each rule. Skip recommendations already in the instructions or already in earlier `log.md` sections unless a new session adds fresh evidence — then cite it as "recurring."

### 6. Old-conversation report and delete candidates

Recompute from **all** enumerated conversations (not just new ones): every conversation whose `last_active` is more than 3 days before today gets a report record: agent, project, date, one-line summary (reuse from `log.md` if previously summarized), KEEP/DELETE + reason.

Only conversations whose `last_active` is on or before the date 30 calendar days before today are eligible for DELETE review. Younger conversations remain in the old-conversation report but are never presented for deletion.

Suppress ids in `approved_keep`. Conversations the user deleted since the last run drop out naturally — they no longer enumerate.

### 7. Review results interactively

1. Post a one-line audit count. Keep KEEP-only summaries and the old KEEP table out of chat; they remain in `log.md`.
2. Combine new, resumed, and old DELETE recommendations into one deduplicated list, but include only conversations eligible under the 30-day cutoff. Present the whole list in one `ask` call with a `<booldeck yes="Approve" no="Deny">`: one card per conversation, naming agent/project/date and giving the summary plus deletion reason. Do not split the review by agent or age. Jake answers each card and submits the batch once. If there are none, say "No DELETE recommendations." On Approve, immediately delete that conversation and its associated artifacts: omp transcript, sidecar directory, and lock files; Crush session and dependent database rows; or the Copilot session-state directory. Remove each deleted id from `seen`. On Deny, retain the conversation and add its id to `approved_keep` during persistence.
3. Review instruction suggestions after the deletion review. Present **all** suggestions in one `ask` call with one `<booldeck yes="Approve" no="Deny">`: one card per suggestion containing the proposed rule and its evidence. Jake answers each card and submits the batch once. Record an omitted answer as skipped. After the batch arrives, invoke `writing-for-agents` once and implement every approved rule: add it to `~/.agents/instructions/personal.md`, then synchronize `~/Repos/jakehildreth/.github/copilot-instructions.md` using their existing managed-block conventions. Each approved suggestion is complete when both files contain the rule and their surrounding instructions remain intact.

Delete only conversations explicitly approved in this review. Never delete skipped, denied, or unreviewed conversations.

### 8. Persist

Append a dated section to `log.md` with the new summaries, recommendations, DELETE-review outcomes, deletions executed, instruction-review outcomes, and paths changed for approved rules. Update `state.json`: `last_audit` = today, (`seen` ∪ today's ids) − deleted ids. Add ids to `approved_keep` when the user denies their deletion or otherwise explicitly says to keep them.

## Failure modes to handle

- **Copilot automation sessions** share one prompt; never summarize them individually past the first run.
- **Empty/errored sessions** (no assistant reply, zero events) get a one-line summary and a DELETE judgment. Do not dig.
- **Crush db locked or moved**: note it, check the `~/Repos/<name>` fallback path, move on.
- **A subagent returns nothing usable**: retry once with a narrower session list, then note the gap in the report.
