---
name: groundhog
description: "Daily audit of the user's agent conversations across omp, Crush, and GitHub Copilot CLI: same sessions, same mistakes, every day — until the instructions learn. Summarizes conversations, recommends improvements to global instructions (AGENTS.md / ~/.agents/instructions/), and lists conversations older than 3 days with KEEP/DELETE judgments. Use to audit agent conversations, improve global instructions, or when the user runs /groundhog."
---

Daily audit of every agent conversation, across all three agent tools the user runs:

- **omp**: the eval `archive` namespace (`project="*"`)
- **Crush**: SQLite at `<repo>/.crush/crush.db` per project; enumerate projects from `~/.local/share/crush/projects.json`
- **Copilot CLI**: `~/.copilot/session-state/*/events.jsonl` (JSONL of typed events; `workspace.yaml` in the same dir has the cwd and timestamps)

Scope: conversations run from or about `~/Repos`, plus the daily backlog-sync automation runs wherever they live (their cwd is under `~/.copilot/chats/`). These three agents only.

State lives in this skill's directory:

- `state.json` — `{ "last_audit": "YYYY-MM-DD", "seen": { "omp": [...ids], "crush": [...ids], "copilot": [...ids] }, "approved_keep": [...ids] }`
- `log.md` — the running audit log, one dated section per run

## Process

### 1. Load state

Read `state.json`. Missing or unreadable → first run: audit everything and bootstrap `seen`. `approved_keep` missing → treat as empty.

### 2. Enumerate all conversations

- **omp**: `await archive.sessions({ project: "*", limit: 500, silent: true })`. Keep sessions whose project is `~/Repos` or below. Skip the session you are currently running in.
- **Crush**: `projects.json` entries may be stale — verify each `data_dir` exists; when a path has moved, re-check `~/Repos/<name>/.crush/crush.db`. Db locked or unreadable: note it and move on. For each live db: `sqlite3 <db> "select id, title, created_at, updated_at from sessions"` (timestamps are unix seconds).
- **Copilot**: list `~/.copilot/session-state/`; for each dir record id, `workspace.yaml` cwd, and the newest mtime of `events.jsonl` / `workspace.yaml`. A session with no `events.jsonl` and zero checkpoints is an empty provisioning artifact — one-line summary, DELETE judgment, no parsing.

Record each as `(agent, id, project, created, last_active, size)`.

### 3. Partition

`new = all − seen`. Also re-audit any `seen` conversation whose `last_active` is after `last_audit` (resumed across midnight) — merge new findings into its existing log entry rather than duplicating it.

### 4. Summarize new conversations

Delegate to parallel subagents, one per agent type with new sessions (skip types with none). A subagent that returns nothing usable: retry once with a narrower session list, then note the gap in the report. Each subagent gets the session list with ids and locations, and returns per conversation:

- agent, project, id, dates, size
- 2–4 sentence summary: what the user wanted, what happened, outcome
- friction: misunderstandings, ignored instructions, wasted effort; what instruction would have prevented it
- KEEP / DELETE judgment with a one-line reason (value: decisions/rationale worth keeping vs. reproducible one-shot)

Empty or errored sessions (no assistant reply, zero events): one-line summary and a DELETE judgment only.

Summarization method per agent:

- **omp**: read transcripts through `archive` only: `await archive.transcript(id, { budget: 20000 })`, zoom with `turns`/`detail` when needed.
- **Crush**: `.schema messages` first, then extract text from the `parts` JSON column, ordered by `created_at`. Sample a representative slice.
- **Copilot**: inspect the event schema first, then filter `events.jsonl` with jq/python for user messages, assistant messages, and tool errors. The backlog-sync automation sessions share one prompt — summarize them as ONE combined entry after reading 2–3 representative runs.

### 5. Instruction-improvement report

From the friction items across today's new summaries, propose concrete additions to the user's global instructions (`~/.agents/instructions/` or `~/AGENTS.md`). Rank by evidence. Cite the session that motivates each rule. Skip recommendations already in the instructions or already in earlier `log.md` sections unless a new session adds fresh evidence — then cite it as "recurring."

### 6. Delete-candidates table

Recompute from **all** enumerated conversations (not just new ones): every conversation whose `last_active` is more than 3 days before today gets a table row: agent, project, date, one-line summary (reuse from `log.md` if previously summarized), KEEP/DELETE + reason.

Suppress ids in `approved_keep`. Conversations the user deleted since the last run drop out naturally — they no longer enumerate.

### 7. Report in chat

1. New conversations this run: one summary block each (or "no new conversations").
2. Instruction-improvement recommendations.
3. The delete-candidates table.

Report only. Deletion is the user's call.

### 8. Persist

Append a dated section to `log.md` with the new summaries and recommendations. Update `state.json`: `last_audit` = today, `seen` ∪ today's ids. Add ids to `approved_keep` only when the user explicitly says to keep a flagged conversation.
