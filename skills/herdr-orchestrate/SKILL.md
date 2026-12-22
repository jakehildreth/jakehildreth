---
name: herdr-orchestrate
description: "Take an application idea or existing spec through Wayfinder, a fresh Herdr orchestrator, and up to four interactive implementation workers in the current Herdr space. Use when Jake asks to start or resume this lifecycle."
---

# Herdr Orchestrate

Run the full application lifecycle in the current Herdr space: design with Wayfinder, hand off to a fresh orchestrator, then implement through up to four persistent workers.

The initiating session is the **coordinator**. It is the only session that questions Jake and the only session that spawns Wayfinder continuations or the implementation orchestrator. Wayfinder sessions send questions to the coordinator and wait; they never contact Jake or spawn sessions. After handoff, the implementation orchestrator owns worker spawning and technical communication. It routes every Jake-facing question through the coordinator.

Accept ordinary natural language. Default to the current repository, GitHub Issues, up to four workers, and the same agent harness as the current session. An identified spec path or spec issue URL means design is already complete; a Wayfinder map reference means design is still in progress.

Jake's global interaction rules take precedence over interview formatting in
reused skills. Ask one question at a time without a recommendation. Present
options in random order with scored pros and cons when a question has options.

Reuse these skills rather than copying their processes:

- `wayfinder` for design decisions
- `to-spec` for the specification
- `handoff` for the session boundary
- `to-tickets` for the implementation graph
- `tdd` for implementation
- `pr` for pull requests
- `code-review` for reviews

If the current harness does not expose one of these skills or disables its model invocation, read `~/.agents/skills/<name>/SKILL.md` and follow it directly as part of this explicitly invoked lifecycle. Keep its referenced resources relative to that directory. This fallback applies to `wayfinder`, `to-spec`, `handoff`, and `to-tickets` even when Copilot lists them as available but model-disabled.

## 1. Reach a specification

If this invocation includes an orchestrator handoff, read the supplied spec and start at section 3. Do not create another orchestrator. Only the fresh session created in section 2 uses this shortcut.

If this invocation references a Wayfinder map by path, URL, or number and no completed spec is identified, resume `wayfinder` with that map. Do not treat the map issue as a completed spec.

Otherwise, if Jake supplied an identified spec, read it and continue to handoff. If he supplied an application idea, invoke `wayfinder` with that idea.

Wayfinder owns design decisions; the coordinator owns Wayfinder sessions and every Jake-facing question. Respect Wayfinder's session boundaries: charting stops after map creation, and a working session resolves only one decision ticket except for research. When a working session ends with open tickets or unspecified fog, it reports its result to the coordinator and stops. The coordinator spawns the next interactive Wayfinder session with the procedure under **Harness rules**. Give it the map, the one-ticket limit, the coordinator's literal terminal ID, and the coordinator question-relay protocol. Do not claim the whole map can complete in one session.

The coordinator spawns every research subagent. A Wayfinder session that needs research reports that need to the coordinator instead of spawning it.

When the map has no open tickets or unspecified fog and its destination is a specification, the final Wayfinder session reports completion to the coordinator and stops. The coordinator invokes `to-spec`, synthesizes the recorded decisions, and presents the testing-seam confirmation to Jake. Publish the spec to the configured GitHub tracker.

This phase is complete when the spec is readable through a stable path or issue URL and includes implementation and testing decisions.

## 2. Hand off to a fresh orchestrator

The coordinator invokes `handoff` for an implementation-orchestration session. Point to the spec and design artifacts instead of duplicating them. Name `to-tickets`, `tdd`, `pr`, and `code-review` as suggested skills.

Determine all of these from the running environment:

- The current harness: `omp` or `copilot`.
- The current terminal's literal ID from `HC_TERMINAL_ID`.
- The current Herdr space from `herdr-app ls`.

Verify `herdr-app`, `hc`, `gh`, and Git are available. Verify the repository has a reachable GitHub remote. Stop for Jake's direction if the remote or required authentication is missing; do not create a repository silently.

Spawn the fresh orchestrator automatically with the interactive-session procedure under **Harness rules**. The coordinator creates it; Jake does not need to start or resume it. Use the same harness and Herdr space, pass the spec and handoff pointers in its first task, and capture its terminal ID. Include the coordinator's literal terminal ID and the coordinator question-relay protocol. Ask it to invoke `/herdr-orchestrate` with the handoff and begin at the implementation phase.

Complete every verification step in that procedure before treating the handoff as complete. The coordinator remains available to relay orchestrator escalations and deliver the final report. The orchestrator owns all later implementation work and worker communication.

## 3. Build the implementation graph

The orchestrator reads the spec, handoff, repository instructions, and current tracker state before changing anything. For a fresh run, it generates a real UUID as the run ID. For a resume request, it discovers the existing run ID using the procedure below. It reads its own literal terminal ID from `HC_TERMINAL_ID`. It never reuses the Wayfinder session's terminal ID.

Invoke `to-tickets` with the spec. Use its vertical-slice rules, dependency graph, and issue template. For this autonomous run, review granularity and blocking edges within the orchestrator instead of interrupting Jake for the usual ticket-breakdown quiz. Escalate unresolved product decisions to the coordinator, which presents the question to Jake.

Choose the smallest worker count that fits the independent lanes in the implementation graph, from one to four. Small or serial work uses one worker; do not create idle workers to reach four.

For parity work, run and inspect the reference implementation before publishing issues. Put observed behavior and compatibility contracts in each issue's acceptance criteria. Resolve reference semantics during planning rather than PR review.

Create any missing `ready-for-agent`, `herdr:lane-1` through `herdr:lane-4`, `herdr:in-progress`, `herdr:in-review`, and `herdr:blocked` labels before assigning them. Publish issues in dependency order. Use GitHub's native blocking relationships when available and the issue body's `Blocked by` section otherwise. Apply `ready-for-agent` to implementation issues and assign every issue to exactly one lane.

A lane is an exclusive work queue. Workers never claim from another lane, so no shared-label claim race exists. The orchestrator may rebalance lanes while a worker is idle.

Create one separate worktree per worker from the repository's default branch. Keep the orchestrator's checkout separate. Each worker gets one worktree and may create only branches matching `agent/<run-id>/*`.

### Resume an existing run

For a resume request, locate the existing run before creating resources. Inspect open implementation issues and PRs, `agent/<run-id>/*` branches, Git worktrees, and Herdr terminals. Confirm exactly one matching run; escalate an ambiguous run to the coordinator for Jake's decision. Reuse live worker sessions and their worktrees, and review existing PRs before spawning missing workers or creating branches. Continue at the earliest incomplete graph, worker, review, or integration step. The resume is ready to continue when every existing resource is accounted for and no duplicate session or branch has been created.

## 4. Start up to four persistent workers

Spawn each worker with the interactive-session procedure under **Harness rules**. Start the same interactive harness as the orchestrator, set the worker's worktree as its folder, and capture every terminal ID. Do not use print or one-shot prompt modes. Complete every verification step for one worker before starting the next.

Give each worker its lane, run ID, worktree, spec pointer, and the orchestrator's literal terminal ID. Include this protocol in its first task:

```text
You are an implementation worker for run <run-id>.
Work only in your assigned worktree and lane <lane>.
Read the specification at <spec-pointer> and your lane's GitHub Issues.

Loop until your lane has no ready issues:
1. Select the oldest open issue in your lane labelled ready-for-agent
   whose blockers are all closed.
2. Claim it: remove ready-for-agent, add herdr:in-progress, and comment
   with your new branch name.
3. Fetch the remote immediately, then create
   agent/<run-id>/<issue-number>-<slug> from origin/<default-branch>
   so every branch includes the latest merged prerequisites.
4. Read the issue, specification, repository instructions, glossary, and ADRs.
5. Invoke tdd. Treat the specification's confirmed testing decisions and
   the issue's public acceptance criteria as the approved test seams.
   Ask the orchestrator before introducing a different seam.
6. Implement only the issue's acceptance criteria and run the relevant checks.
   For user-facing changes, run real CLI or UI UAT with isolated fixtures.
   Record exact commands, environment, and observed output for PR Evidence.
   Automated tests do not replace required UAT.
7. Invoke pr when writing the PR body. Include Closes #<issue-number>.
   Commit and push your issue branch, then open a PR targeting the
   repository's default branch.
8. Replace herdr:in-progress with herdr:in-review.
9. Report the issue, PR, and verification results to the orchestrator with:
   hc send <orchestrator-terminal-id> "<result>"
10. Continue to the next ready issue.

Jake's invocation of /herdr-orchestrate grants the scoped Herdr orchestration
exemption in his global instructions for this run. You may create conventional
commits, push only agent/<run-id>/* branches, and create or update PRs for
those branches without per-commit approval.

Do not start subagents. Do not push the default branch, merge PRs, force push,
create tags or releases, or contact Jake directly. Do not change another
worker's lane or worktree.

When the orchestrator requests rework, replace herdr:in-review with
herdr:in-progress, update the existing issue branch and PR, run the checks,
push follow-up commits, restore herdr:in-review, and report the result for
another review. Do not create a replacement branch or PR.

If blocked, add herdr:blocked and send the exact blocker to the orchestrator.
If no issue is ready, report that you are idle and wait for the orchestrator.
When the orchestrator wakes you, recheck your lane immediately.
Keep this session interactive and available for rework.
```

## 5. Review and integrate

The orchestrator monitors workers by their terminal IDs with `hc get`, `hc read`, and individual `hc wait` calls. GUI tabs created by `herdr-app` are independent sessions, so `hc wait --children` does not monitor them.

For each PR:

1. Verify the branch, linked issue, closing reference, acceptance criteria, required UAT evidence, and CI results.
2. Fetch and check out the PR branch in the orchestrator's separate checkout. Invoke `code-review` with `origin/<default-branch>` as the fixed point and the spec as the spec source so the review sees the actual PR diff against the latest integrated tip.
3. Send concrete rework instructions to the owning worker when required and review the updated existing PR again.
4. After review and CI pass, merge by pull request with a merge commit only when authorized by the repository and Jake's standing rules. Request merge approval through the coordinator when that authority is absent.
5. Confirm the PR's closing reference closed the linked issue. Close it explicitly with an integration comment only if the reference failed. Remove any `herdr:in-progress`, `herdr:in-review`, or `herdr:blocked` label from the closed issue.
6. Unblock dependent issues, rebalance idle lanes when useful, and send each affected idle worker an `hc send` wake-up so it rechecks its lane.

Keep routine technical decisions inside the orchestration run. Record reversible assumptions in the relevant issue.

Escalate to the coordinator only for:

- A product decision that changes requirements or user-visible behavior.
- Missing credentials, permissions, protected resources, or merge authorization required by the repository or standing instructions.
- Destructive or irreversible actions.
- A semantic merge conflict that requires a product choice.
- The same blocker after two focused attempts.
- Work outside the approved spec or run scope.

Use the coordinator question-relay protocol under **Harness rules**. The orchestrator sends one structured question to the coordinator and waits. The coordinator presents it to Jake and returns the structured answer. Workers continue to report only to the orchestrator.

The run is complete when every implementation issue is closed or blocked and every open PR has been integrated or explicitly deferred. The orchestrator sends one report containing merged PRs, verification results, remaining blockers, and assumptions to the coordinator, which returns it to Jake. Leave worker sessions and worktrees available for inspection; clean them up only with Jake's approval.

When Jake approves cleanup through the coordinator:

1. Confirm every worker is idle and every worker worktree is clean. Preserve uncommitted work and escalate to the coordinator for Jake's direction.
2. Close each worker tab by its `herdr.tab` label, not its terminal ID: `herdr-app do tab.close --id <tab-id> --confirmed true`. Confirm the worker terminal has finished.
3. Remove each worker worktree with `git worktree remove <path>` and delete temporary handoff files created for the run.
4. Delete merged issue branches locally and remotely. If the orchestrator checkout holds the default branch, detach it at the integrated commit so the original checkout can use that branch.
5. Switch the original repository checkout to the default branch and fast-forward it from the remote. Preserve untracked and uncommitted files. Delete the temporary design or prototype branch when Jake requests it; force-delete unmerged work only with his explicit approval.
6. Report the removed sessions, worktrees, branches, and temporary files. Name any orchestrator checkout retained for the current session.

## Harness rules

### Spawn and verify an interactive session

The coordinator spawns Wayfinder continuations and the fresh implementation orchestrator. The implementation orchestrator spawns workers. Use this procedure for each session:

1. Create a visible tab with the complete first task in the launch command:

   ```sh
   herdr-app do tab.new \
     --name "<session-name>" \
     --space "<space-id>" \
     --folder "<absolute-folder>" \
     --argv '["omp"]' \
     --task "<complete-first-task>" \
     --focus false
   ```

   Replace `omp` with `copilot` when that is the current harness. Capture the returned terminal ID.
2. Inspect the terminal with `hc get <terminal-id>` and `hc read <terminal-id>`.
3. Confirm all of this before proceeding:
   - `state` is `live`, `status.app` is the expected harness, and the harness is ready or working.
   - The working folder and `herdr.space` label are correct.
   - The complete first task is present in the launch `argv`.
   - `hc read` shows that the harness started and received the task, not merely that a process exists.
4. If the harness is not ready, resolve the startup or trust prompt shown by `hc read`. If the task was not delivered, read again and then send it once. Never blindly resend a task that may already have arrived. Start the next worker only after the current worker passes these checks.

### Relay questions through the coordinator

Give every Wayfinder session and the implementation orchestrator the coordinator's literal terminal ID. A session that needs Jake sends exactly one structured packet and then ends its turn, leaving itself available for the coordinator's answer. It does not open a question form or contact Jake directly.

Use this packet shape for Wayfinder decisions, testing-seam confirmations, and orchestrator escalations:

```text
COORDINATOR_QUESTION
source: <wayfinder|orchestrator>
reference: <ticket-url, spec-url, or run-id>
question_id: <stable-unique-slug>
context: <facts and settled decisions needed to answer>
options:
  - value: <stable-machine-value>
    text: <complete option>
    pros:
      - <pro> | <impact 1-5>
    cons:
      - <con> | <impact 1-5>
END_COORDINATOR_QUESTION
```

The coordinator handles each packet as follows:

1. Validate that it contains one question and that its reference matches the active design or run.
2. Present the complete question to Jake. Preserve every option's text and scores, calculate each option's pro and con subtotals and bold total, and randomize option order without giving a recommendation.
3. Return Jake's selection with `hc send <session-terminal-id> "<answer>"`. Use this answer shape:

   ```text
   COORDINATOR_ANSWER
   question_id: <same-stable-unique-slug>
   value: <selected-machine-value>
   text: <complete selected option or Jake's free-text answer>
   END_COORDINATOR_ANSWER
   ```

The receiving session validates the question ID before applying the answer. It resumes from the answer instead of asking the question again. A native question form in a Wayfinder or orchestrator terminal is a protocol failure: cancel it and restate this protocol instead of pasting an answer into the form.

Every Wayfinder first task also includes these completion rules:

- Resolve at most one decision ticket, record its resolution, and update the map and any newly surfaced tickets.
- Send `WAYFINDER_TICKET_COMPLETE` with the map, resolved ticket, and remaining frontier to the coordinator, then stop.
- Send `WAYFINDER_MAP_COMPLETE` when no tickets or fog remain, then stop. The coordinator owns `to-spec` and the implementation handoff.
- Report any required research to the coordinator instead of spawning a research agent.

`first_message.sent` tracks tasks launched through `hc run`. A `herdr-app do tab.new --task` launch passes the task as the harness's command-line argument, so `first_message` can be `null` or absent. That is not a delivery failure. For `tab.new`, the launch `argv` plus `hc read` is the delivery proof. If `first_message.sent` is explicitly `false`, follow the recovery step above.

- Use `herdr-app` to create and arrange GUI sessions; use `hc` to send prompts and inspect terminal state.
- Keep every spawned session in the same harness and Herdr space as its parent session.
- Substitute literal terminal IDs into worker prompts. Never rely on an environment variable expanded in a different terminal.
- Do not add `--yolo`, `--allow-all`, or broad tool pre-approval. Existing harness permissions still apply.
