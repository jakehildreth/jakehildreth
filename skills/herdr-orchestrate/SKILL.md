---
name: herdr-orchestrate
description: "Take an application idea or existing spec through Wayfinder, a fresh Herdr orchestrator, and four interactive implementation workers in the current Herdr space. Use when Jake asks to start or resume this lifecycle."
---

# Herdr Orchestrate

Run the full application lifecycle in the current Herdr space: design with Wayfinder, hand off to a fresh orchestrator, then implement through four persistent workers.

Accept ordinary natural language. Default to the current repository, GitHub Issues, four workers, and the same agent harness as the current session. An identified spec path or spec issue URL means design is already complete; a Wayfinder map reference means design is still in progress.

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

Wayfinder owns the design process. Respect its session boundaries: charting stops after map creation, and a working session resolves only one decision ticket except for research. When a Wayfinder session ends, tell Jake to resume this skill with the map. Do not claim the whole map can complete in one session.

When the map has no open tickets or unspecified fog and its destination is a specification, invoke `to-spec`. Synthesize the recorded decisions without another interview, except for the testing-seam confirmation that `to-spec` requires. Publish the spec to the configured GitHub tracker.

This phase is complete when the spec is readable through a stable path or issue URL and includes implementation and testing decisions.

## 2. Hand off to a fresh orchestrator

Invoke `handoff` for an implementation-orchestration session. Point to the spec and design artifacts instead of duplicating them. Name `to-tickets`, `tdd`, `pr`, and `code-review` as suggested skills.

Determine all of these from the running environment:

- The current harness: `omp` or `copilot`.
- The current terminal's literal ID from `HC_TERMINAL_ID`.
- The current Herdr space from `herdr-app ls`.

Verify `herdr-app`, `hc`, `gh`, and Git are available. Verify the repository has a reachable GitHub remote. Stop for Jake's direction if the remote or required authentication is missing; do not create a repository silently.

Use `herdr-app do tab.new` to start a fresh interactive session with the same harness. Pass `--space <resolved-space-id> --focus false`, the spec and handoff pointers in its first task, and capture its terminal ID. Ask it to invoke `/herdr-orchestrate` with the handoff and begin at the implementation phase.

Inspect the new terminal with `hc get` and `hc read`. Confirm the interactive harness is ready and the first task was delivered. If `first_message.sent` is false or the harness is not ready, resolve the readiness problem before sending once; read first and never blindly resend a task that may already have arrived.

The current session stops only after the orchestrator is ready and its first task is confirmed. The orchestrator owns all later implementation work and worker communication.

## 3. Build the implementation graph

The orchestrator reads the spec, handoff, repository instructions, and current tracker state before changing anything. It generates a real UUID as the run ID and reads its own literal terminal ID from `HC_TERMINAL_ID`. It never reuses the Wayfinder session's terminal ID.

Invoke `to-tickets` with the spec. Use its vertical-slice rules, dependency graph, and issue template. For this autonomous run, review granularity and blocking edges within the orchestrator instead of interrupting Jake for the usual ticket-breakdown quiz. Ask Jake only when a product decision is unresolved.

Create any missing `ready-for-agent`, `herdr:lane-1` through `herdr:lane-4`, `herdr:in-progress`, `herdr:in-review`, and `herdr:blocked` labels before assigning them. Publish issues in dependency order. Use GitHub's native blocking relationships when available and the issue body's `Blocked by` section otherwise. Apply `ready-for-agent` to implementation issues and assign every issue to exactly one lane.

A lane is an exclusive work queue. Workers never claim from another lane, so no shared-label claim race exists. The orchestrator may rebalance lanes while a worker is idle.

Create four separate worktrees from the repository's default branch. Keep the orchestrator's checkout separate. Each worker gets one worktree and may create only branches matching `agent/<run-id>/*`.

## 4. Start four persistent workers

Use `herdr-app do tab.new` for each worker. Start the same interactive harness as the orchestrator, set the worker's worktree as its folder, pass `--space <resolved-space-id> --focus false`, and capture every terminal ID. Do not use print or one-shot prompt modes. After every launch, inspect `hc get` and `hc read`, confirm the harness is ready and the first task was delivered, and recover a failed first-message delivery before starting the next worker.

Give each worker its lane, run ID, worktree, spec pointer, and the orchestrator's literal terminal ID. Include this protocol in its first task:

```text
You are one of four implementation workers for run <run-id>.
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

1. Verify the branch, linked issue, closing reference, acceptance criteria, and CI results.
2. Fetch and check out the PR branch in the orchestrator's separate checkout. Invoke `code-review` with `origin/<default-branch>` as the fixed point and the spec as the spec source so the review sees the actual PR diff against the latest integrated tip.
3. Send concrete rework instructions to the owning worker when required and review the updated existing PR again.
4. After review and CI pass, merge by pull request with a merge commit only when authorized by the repository and Jake's standing rules. Request merge approval when that authority is absent.
5. Confirm the PR's closing reference closed the linked issue. Close it explicitly with an integration comment only if the reference failed.
6. Unblock dependent issues, rebalance idle lanes when useful, and send each affected idle worker an `hc send` wake-up so it rechecks its lane.

Keep routine technical decisions inside the orchestration run. Record reversible assumptions in the relevant issue.

Contact Jake only for:

- A product decision that changes requirements or user-visible behavior.
- Missing credentials, permissions, protected resources, or merge authorization required by the repository or standing instructions.
- Destructive or irreversible actions.
- A semantic merge conflict that requires a product choice.
- The same blocker after two focused attempts.
- Work outside the approved spec or run scope.

The run is complete when every implementation issue is closed or blocked and every open PR has been integrated or explicitly deferred. Return one report containing merged PRs, verification results, remaining blockers, and assumptions. Leave worker sessions and worktrees available for inspection; clean them up only with Jake's approval.

## Harness rules

- Use `herdr-app` to create and arrange GUI sessions; use `hc` to send prompts and inspect terminal state.
- Keep every spawned session in the same harness as its parent session.
- Substitute literal terminal IDs into worker prompts. Never rely on an environment variable expanded in a different terminal.
- Do not add `--yolo`, `--allow-all`, or broad tool pre-approval. Existing harness permissions still apply.
