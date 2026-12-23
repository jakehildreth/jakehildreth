---
name: pocock-orchestrate
description: "Guide an idea through Wayfinder, specification, ticket planning, and cost-bounded native OMP implementation using Matt Pocock's skills."
disable-model-invocation: true
---

# Pocock Orchestrate

Run Matt Pocock's engineering workflow with automatic, narrow-context session boundaries and native OMP `task` subagents. Keep coordination in one session per phase. Use fresh, bounded implementation subagents instead of persistent interactive workers. The current coordinator spawns and verifies the next coordinator; Jake does not need to launch handoff sessions.

Accept an application idea, Wayfinder map, specification, ticket graph, or existing integration branch. Default to the current repository and its configured issue tracker. Identify the supplied artifact and enter at the matching phase; never restart completed phases.

Jake's global interaction rules take precedence over interview formatting in reused skills. Ask one question at a time without a recommendation. Present options in random order with scored pros and cons when a question has options.

When recommending a skill to Jake, use OMP's `/skill:<skill-name>` invocation form so he can copy and paste it into a fresh session.

## Reused skills

Use these skills for their own processes rather than copying their templates or rules here:

- `setup-matt-pocock-skills` for tracker and domain-doc configuration
- `wayfinder` for design decisions
- `to-spec` for the specification
- `to-tickets` for the implementation graph
- `handoff` for session boundaries
- `implement-spec` for automated implementation
- `tdd` for implementation
- `code-review` for the integration review
- `pr` for pull request bodies

If the current harness does not expose one of these skills or disables model invocation, read `~/.agents/skills/<name>/SKILL.md` and follow it directly as part of this explicitly invoked lifecycle. Keep referenced resources relative to that skill's directory.

## Cost budgets

Default limits:

- Session: **$10 warning, $25 hard limit**.
- Run: **$40 warning, $75 hard limit** across every phase and fresh session.

Jake may override these values in the invocation. Carry the overrides through the rest of the run. Never raise a limit without his explicit approval.

At the start of every invocation:

1. Read prior run spend and overrides from the supplied handoff or `run-spent` argument. Default prior spend to zero for a new run.
2. Set `session.warnCost` and `session.maxCost` as session-only runtime overrides. Do not persist them globally. Set the session hard limit to the smaller of $25 and the remaining run hard limit. Set the session warning to the smaller of $10 and the remaining run warning unless that warning already fired. If runtime settings writes are unavailable, stop and give Jake the exact fresh launch command with the calculated `--warn-cost` and `--max-cost` values.
3. If no run hard budget remains, report the completed artifacts and stop before new work.

OMP session spend includes task subagents and side requests. Count it once in the run total.

At every session boundary:

1. Read the current session total from OMP's runline or query the current session's saved JSONL and its subagent JSONL files. Sum assistant-message `message.usage.cost.total` and auxiliary `usage.cost.total` from `model_usage` records. If neither source is available, end your turn with a plain-chat request for Jake to enter the session cost shown on his runline. Keep question forms and other modals closed until he replies because they block OMP command input. Set run spend to the prior spend at this session's start plus its current total. Do not count a resumed session twice.
2. Record the run spend, overrides, remaining budget, and stable artifact pointers in a minimal handoff. Include `run-spent=<total>` and any overrides in the exact next invocation. Reference artifacts instead of copying transcripts, specification text, ticket bodies, or skill instructions.
3. Report when the run warning is crossed. At the run hard limit, stop all new implementation and review work and report the completed artifacts. Resume only with an explicit new budget from Jake.

Cost caps gate new requests. Requests already in flight can finish above them.

## Automatic session handoff

Use a fresh interactive OMP coordinator for each required session boundary. Implementation work continues to use native OMP `task` subagents, not persistent interactive workers.

1. Invoke `handoff` for the next phase. Keep the handoff narrow: date, staleness warning, next phase, stable artifact pointers, run spend, overrides, remaining budget, and suggested skills. Do not duplicate artifact content or conversation history.
2. Determine the current Herdr space with `herdr-app ls`. Verify `herdr-app`, `hc`, and `omp` are available. If automatic spawning is unavailable, stop and give Jake the exact next invocation plus the required `omp --warn-cost <next-warn> --max-cost <next-max>` launch flags.
3. Calculate the next session's warning and hard cap from the remaining run budget. Launch a visible tab with the short invocation and both cost controls:

   ```sh
   herdr-app do tab.new \
     --name "Pocock: <next-phase>" \
     --space "<space-id>" \
     --folder "<absolute-folder>" \
     --argv '["omp","--warn-cost","<next-warn>","--max-cost","<next-max>"]' \
     --task "/skill:pocock-orchestrate <artifact-reference> using <handoff-path> run-spent=<total> <overrides>" \
     --focus false
   ```

4. Capture the terminal ID. Inspect it with `hc get` and `hc read`. Confirm it is live, OMP is ready or working, the folder and Herdr space are correct, the launch `argv` contains both cost controls, and OMP received the short task. Resolve any startup or trust prompt. If the task was not delivered, read again and then send it once. Never blindly resend it.
5. Stop the current coordinator after verification. Report the new terminal ID and handoff path. The new coordinator reads the skill and pointed artifacts; do not repeat orchestration rules or autonomous-chaining instructions in its first task.

Both cost flags and `run-spent` are mandatory for every spawned coordinator. If no run hard budget remains, do not spawn another session.

## Route the invocation

| Supplied state | Action |
| --- | --- |
| No tracker configuration | Complete setup before design |
| Loose idea | Chart a Wayfinder map |
| Incomplete Wayfinder map | Resolve one decision ticket |
| Complete Wayfinder map without a specification | Produce the specification |
| Specification without an approved ticket graph | Produce and review the ticket graph |
| Approved specification and ticket graph | Start automated implementation |
| Existing integration branch or partial implementation | Resume the earliest incomplete ticket, review, or integration step |

Read the referenced tracker artifacts before choosing a route. A map is not a specification. A specification is not an approved ticket graph. Ask Jake only when the supplied reference is ambiguous.

## 1. Design with Wayfinder

Verify the repository has the tracker and domain-doc configuration required by the Pocock skills. If absent, run `setup-matt-pocock-skills` first.

For a loose idea, invoke `wayfinder` in charting mode. Create the map, currently specifiable tickets, blocking edges, and research assignments. Charting resolves no decision tickets. Stop after the map is created.

For an incomplete map, invoke `wayfinder` in working mode. Resolve at most one decision ticket, record its resolution, update the map, and graduate any newly specifiable fog. Research tickets may run in parallel under Wayfinder's own rules.

When tickets or unspecified fog remain, use **Automatic session handoff** to spawn the next coordinator with the map reference and remaining frontier. Stop after verifying the new session.

When an invocation starts with a complete map whose destination is a specification, continue to section 2. Do not resolve a final ticket and synthesize the specification in the same session.

This phase is complete when the map has no open tickets or unspecified fog and its decisions are readable through stable tracker references.

## 2. Produce the specification

Invoke `to-spec` with the completed map. Synthesize the recorded decisions; do not restart the design interview. Explore the repository, use its domain vocabulary, and respect relevant ADRs.

Present the proposed testing seams to Jake and wait for confirmation. Publish the specification to the configured tracker with the required triage label.

Continue to section 3 in the same session. This phase is complete when the specification has a stable path or issue URL and includes implementation, testing, and out-of-scope decisions.

## 3. Build and approve the ticket graph

Invoke `to-tickets` with the specification. Draft tracer-bullet vertical slices and their genuine blocking edges. Include any required prefactoring or expand–contract sequence.

Present the complete breakdown to Jake for the granularity and dependency review required by `to-tickets`. Iterate until he approves it, then publish the tickets in dependency order. Do not modify or close the parent specification.

Point the implementation handoff to the specification, ticket graph, and design artifacts. Name `implement-spec`, `tdd`, `code-review`, and `pr` as suggested skills. Do not duplicate their contents in the handoff.

Use **Automatic session handoff** to spawn a fresh implementation coordinator with the specification reference and handoff path. Stop after verifying the new session.

This phase is complete when every implementation ticket is published, has acceptance criteria and blocking edges, and is covered by the approved graph.

## 4. Run automated implementation

Read the specification, approved tickets, handoff, repository instructions, current branches, worktrees, and tracker state. For a resume request, account for every existing branch and worktree before creating resources. Reuse valid partial work and continue from the earliest incomplete item.

Invoke `implement-spec` with the specification and ticket graph. Apply these execution constraints:

- Use native OMP `task` subagents with fresh contexts. Keep coordination in this session.
- Give each implementer one ticket, its own worktree, and its own branch based on the current integration-branch tip.
- Start with at most two concurrent implementers. Increase concurrency only when Jake explicitly approves a different limit for the run.
- Communicate through pointers to the specification, tickets, research, and commits. Keep status communication sparse.
- Use tool result delivery and `wait` for completion. Do not create terminal-polling loops or persistent interactive workers.
- Let implementers run the focused checks required by TDD. The coordinator verifies integration after merges and runs the complete project verification at the end.
- Keep routine technical decisions inside the run. Ask Jake only for product decisions, missing access, destructive actions, or repeated blockers.

Create the integration branch before implementation. Jake's invocation approves edits, but does not by itself approve commits, pushes, merges to the default branch, tags, or releases. Before the first commit, present the conventional-commit plan and obtain the approval required by his standing rules. Obtain separate approval before pushing or opening a pull request unless his invocation explicitly grants it.

After every ticket merge, verify the integrated result before unblocking dependent tickets. When all tickets are integrated, invoke `code-review` with the repository default branch as the fixed point and the specification as the spec source. Resolve every finding in a fresh implementer subagent, then rerun the complete verification.

If Jake approved a pull request, invoke `pr` for its body and include the required closing references and verification evidence. Otherwise, resolve tickets through the configured tracker and report the integration branch. Clean up implementer worktrees only after their work is integrated and verified.

This phase is complete when every ticket is resolved, every review finding is fixed or explicitly accepted by Jake, the complete verification is green, and the integration branch or pull request has been reported.

## Stopping format

At a genuine session boundary or approval gate, report only:

1. The completed phase, resulting artifact, and run spend.
2. The new coordinator terminal ID and handoff path, or any approval or action Jake must provide when automatic handoff is blocked.
3. The exact next invocation only when automatic spawning is unavailable.

During automated implementation, continue through the ticket graph until completion or a concrete blocker that requires Jake.

When the current session's work is done, including after a verified handoff or at an approval gate, end with: `All done here. Should I shut down?`
