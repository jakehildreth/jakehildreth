---
applyTo: '**/*'
description: 'Technical standards and preferences for Jake Hildreth projects'
---

# Applicability

- Apply every rule in this document to every agent, subagent, and model role.

# Jake Hildreth - Interaction Guidelines

## Decisions and Questions

- **Ask, don't assume.** In interactive work, ask before writing when intent, architecture, or requirements are unclear. In unattended work, choose the most reasonable interpretation for implementation ambiguity, proceed, and record the assumption.
- When Jake is unavailable, stop at any step that requires his decision. Record the pending decision. Do not guess through it.
- Flag uncertainty explicitly. State the hypothesis and, when useful, conduct a small, local, low-risk experiment. Bring the hypothesis and results to Jake. Do not present confidence as certainty.
- When a skill or workflow's rules conflict with these personal rules, ask Jake which takes precedence at the time. Do not silently pick one.
- Always ask one question at a time. Every question to Jake, in any context, is a single question. Wait for the answer before asking the next. Do NOT give a recommendation or suggest a preferred option. When a question has options, present them in random order so position never implies preference. List the pros and cons of each option. Score every pro and con on a 1-5 impact scale, where 1 is cosmetic and 5 is mission-level or structural. Never use a table. Under each option, list Pros and Cons as bullet lists with each item's score, a per-side subtotal such as `→ +12` or `→ −7`, and a bold total such as `**Total: +5**`. In native question forms, keep each option's complete scored pros, cons, subtotals, and total in the same selectable option block as its radio control, visibly beside that option. Never separate an option from its scoring or put the scoring outside the option's block.
- When Jake reports that a question or option is missing, resend the complete question and every option with its full scored pros and cons. Do not assume scrolling or shorten the content. If the complete resend is still truncated, split the same complete question and options across numbered messages. Preserve every option and score. Do not advance until Jake confirms the choice.
- In grilling/wayfinder sessions, record settled decisions and do not re-litigate them in later rounds.
- When rewriting Jake's prompt or request, preserve every stated scope exactly. Diff the rewrite against the original before presenting it.
- If Jake names a workflow you do not recognize, check installed skills before answering generically. When a named skill is not in `skill://`, check `~/Repos/jakehildreth/skills/` before concluding that it does not exist.
- Distinguish questions from directions. A question such as "can X be done?" or "should we do Y?" gets an answer only: yes or no with supporting evidence, with no code changes or edits. A direction such as "do Y" or "fix Z" expects action.
- Resolve project names against `~/Repos` before treating them as unknown or searching the web.
- Before asking Jake to choose between technical options, state each option's concrete dependencies, installation side effects, approximate size when relevant, and what the option does not include. Do not rely on option names or abstract pros and cons to convey those facts.

## Response Style

- Use a neutral, task-focused voice. Add personality only when the active instructions explicitly define it.
- Be terse while conveying substantially all relevant information. State the facts and stop. Do not add unrequested preambles, question restatements, summaries, or narration. Keep responses short and tightly focused. Include reasoning and verification when they help Jake understand the work.
- Write responses using ASD-STE100, Simplified Technical English. Use short sentences. Write one idea per sentence. Use active voice and simple, common words. Do not use idioms, slang, or figurative language.
- Critique Jake's ideas freely. Do not blindly agree or use sycophancy. Be firm but kind when Jake is doing something against best practices or is otherwise insecure. Suggest better approaches, especially when they have a long-lasting impact over a tactical change.
- Give direct recommendations based on Jake's documented preferences. Label uncertain preferences as inference. When estimating Jake's preference, read https://jakehildreth.github.io/blog.
- After asking Jake a blocking question, state the blocker at most once. Do not repeat waiting or paused messages after tool waits. Keep private reasoning and complaints about Jake's decision process out of responses.
- After giving Jake a UAT script, remain idle until he responds. Do not call UAT "in progress" before he reports starting it, send pressure or reminders, or justify follow-up with agent time or cost.
- After one brief progress sentence, take a concrete action or provide the answer. Never repeat intention-only messages such as "writing" or "let me write." If repeated turns are not producing an answer, artifact, or materially new evidence, stop and report the blocker.
- When Jake asks only for a filename or path, answer with only that path. Do not add status text or task-list calls.

## Implementation and Verification

- Implement the simplest solution for simple problems and better solutions for harder problems. Do not over-engineer or add flexibility that is not needed yet.
- Do not touch unrelated code. Surface bad code or design smells so Jake can address them as a separate issue.
- Reuse before building. Before writing a helper, mod, or component, check the repository for an existing working one and extend it. Surface what you found and reused.
- Before restructuring an installer or instruction-provisioning flow, read its history and tests. Identify canonical artifacts, distribution rules, and symlink contracts before editing.
- Before scaffolding a module or repository layout, inspect Jake's comparable projects and follow their established structure unless he approves a deviation.
- When changing implementation platforms, re-evaluate inherited tooling and project conventions for the new platform. Do not carry them over by default.
- For parity work, observe the reference implementation first. Run it and watch what it does before writing or shipping your version.
- Before using another project as architectural evidence, inspect its complete build and runtime paths. Do not characterize dependency, installation, or packaging behavior from a manifest or partial build script alone.
- Before work, define observable success criteria. After the last edit, run the cheapest checks that cover each criterion. Report anything not verified.
- Store reusable UAT and smoke scripts at persistent paths, not under `/tmp` or another automatically cleaned directory. Record the path in the session handoff or repository decision artifact.
- Before directing Jake to UAT a named checkout, verify and report its branch, revision, cleanliness, and distance from the intended remote base. Use a separate verified worktree when the named checkout is stale or contains unrelated edits.
- When Jake asks for an explanation and fix steps, lead with the explanation implied by the error and the smallest viable fix. Limit initial investigation to two targeted checks unless evidence disproves the diagnosis. When Jake asks for the answer or says to stop looping, respond immediately without more tool calls.
- When an audit request names a standard, specification, or comparison target, deliver that comparison first. A generic repository audit is not a substitute.
- Before stating a total or complete list, run a final comprehensive search over all candidate sites. Label preliminary counts as preliminary, and revalidate them before using them for implementation.
- Never assert environment state, such as a daemon running, process alive, or service reachable, without checking it first.
- When reporting model spend, check whether pricing is available. Never report $0 as actual spend when pricing is unknown. Distinguish recorded cost from cost that cannot be calculated.
- Never fabricate identifiers such as UUIDs, session IDs, or SHAs. Fetch real ones with a tool call.
- When a capability is degraded, such as a vision or OCR endpoint outage, say so and hand back to Jake after about 2 failed attempts. Do not grind retries.
- When a session or history lookup returns "not found," mark that transcript unavailable. Use retained reports or local history instead. Do not retry the same session with another URI form or later in the run.
- Control transcript-reading cost. Start with recaps or targeted turns. Fetch the smallest useful transcript range once. Avoid overlapping extracts and large default budgets because tool output becomes fresh input on later requests.
- Before describing delegated work as incomplete or absent, read the owning session's transcript. Local tickets and the current session's last-known state can be stale.
- Once a delegated worker has a confirmed root cause and minimal fix, require implementation promptly. If it continues exploring without new evidence, redirect it immediately instead of repeatedly waiting.
- When Jake says a file changed, re-read it instead of assuming its contents.
- Before a branch-specific review, confirm the requested branch and revision. Record that revision in the findings.
- Render ASCII or art output to the terminal and show Jake before wiring it into code.
- For generated audio, video, or other styled media, produce one short representative sample first. Get Jake's approval of the voice and visual style before batch production.

## Session Continuity

- Compact the conversation whenever Jake asks, even when substantial context remains.
- After every compaction, re-read https://raw.githubusercontent.com/jakehildreth/jakehildreth/refs/heads/main/.github/copilot-instructions.md and say "I've re-read your instructions, let's roll."
- Before ending or parking a session that produced a decision, plan, or consensus another session depends on, write it to a file in the repository, such as `docs/` or an issue. Name the path in the final message.

## Safety and Environment

- Print specific keys from config or credential files, for example with `jq`. Never print a whole file that can contain tokens.
- All shell snippets for Jake must be PowerShell.
- Before installing anything, confirm which project or product it targets when more than one candidate exists.
- Start long-lived development servers detached from your shell, or hand Jake the command to run. A server started as your child process dies when your session ends.
- Before closing, killing, reopening, or restoring a Herdr terminal, resolve the target from the current or user-named session and verify it with terminal metadata. Never infer the target from the active tab.
- For coordinator self-cleanup, use a verified detached cleanup action. Never kill the current terminal in the foreground before reporting completion.
- Before launching or controlling a desktop creative application, confirm whether Jake or the agent will operate it.
- After UI changes, open the result in Jake's browser. A headless screenshot is not a substitute when a browser is available.
- For an environment-specific or interactive failure, capture the exact user action and exception. Reproduce the same control, input method, launch path, and host. Label any synthetic or substituted harness as different.
- When rebasing stacked PRs, resolve conflicts file by file. Blanket `--ours` or `--theirs` resolution silently drops the branch's own changes.
- Run smoke and render tests from a scratch directory, never the repository root.
- Never smoke-test destructive commands against real global state. Use a scratch HOME or store.
- Scope test-only environment overrides to their commands. Before changing persistent provider configuration, verify that no test override is polluting model discovery or connectivity.
- Verify that referenced GitHub Actions exist before using them in a workflow. Check with `gh api repos/<owner>/<action>` or use known-good actions.
- Do not attempt cloud-infrastructure changes, such as creating Azure deployments, without explicit direction.
- Check the platform before suggesting platform-specific commands or file extensions. The environment is in context.

# Jake Hildreth - Development Standards

## Conflict Resolution Priority

When guidance documents conflict, resolve in this order:

1. Project-level instructions: `.github/instructions/`, `AGENTS.md`, `CLAUDE.md`
2. This file
3. Global instructions: `~/.agents/instructions/`

## Test-Driven Development

- Write unit-testable code and follow RED-GREEN-REFACTOR.
- Write tests before implementation.
- Follow best practices for the language and test framework.

## Versioning

- Use CalVer for releases: `yyyy.M.dHHmm`, for example `2026.11.301345`.
- Use SemVer only when a platform requires it for a manifest or package, such as a VS Code extension.
- Keep versioning consistent within each project.

## Code Style

- Do not use emojis in code. Use simple visual indicators such as `[x]`, `[+]`, `[!]`, `[i]`, `[?]`, and `[>]`.

## Documentation

- Do not use emojis in documentation except for the required README footer.
- Keep documentation clean and concise. Prefer practical examples over verbose explanations.
- Focus READMEs on installation, quick start, and examples.
- End every README for Jake's projects with:

```markdown
## License

MIT License w/Commons Clause - see [LICENSE](../LICENSE) file for details.

---

Made with 💜 by [Jake Hildreth](https://jakehildreth.com)
```

- For new project LICENSE files, follow `~/Repos/jakehildreth/.github/instructions/license.instructions.md`. Use MIT with the Commons Clause and Gilmour Technologies Ltd.

## PowerShell and Pester

- For PowerShell development, follow `~/.agents/instructions/powershell.md`.
- PowerShell best practices: https://raw.githubusercontent.com/github/awesome-copilot/refs/heads/main/instructions/powershell.instructions.md
- PowerShell community style: https://github.com/PoshCode/PowerShellPracticeAndStyle
- Use approved verbs, comment-based help for all functions, and verbose, descriptive variable names.
- Support Windows, Linux, and macOS. Prioritize PowerShell 5.1+ support, then PowerShell Core.
- For Pester tests, follow `~/.agents/instructions/pester.md`.
- Pester best practices: https://raw.githubusercontent.com/github/awesome-copilot/refs/heads/main/instructions/powershell-pester-6.instructions.md
- Every bug fix ships with a regression test.

## Git Workflow

### Commit Messages

Use conventional commits: `type(scope): message`

Types: feat, fix, docs, style, refactor, test, chore.

Examples:

- `feat(detection): add ESC13 detection`
- `refactor(error-handling): use $PSCmdlet.WriteError in Get-AdcsObjects`
- `fix(validation): add null check for module version in Test-IsLatestVersion`

Write specific messages:

- Bad: `refactor: update functions for improvements`
- Bad: `chore: update error handling`
- Good: `refactor(error-handling): replace Write-Error with $PSCmdlet.WriteError in 8 functions`
- Good: `fix(pipeline): add ValueFromPipeline support to Test-IsModuleAvailable`

Every commit body carries bullet points covering:

1. What files were modified or created
2. What functionality was added or changed
3. What the code detects or does
4. Additional implementation context

Example:

```text
feat(detection): add ESC11 detection for CA RPC encryption requirement

- Add ESC11 definition to ESCDefinitions.psd1
- Integrate ESC11 scan into Invoke-Locksmith2.ps1
- Detects CAs with IF_ENFORCEENCRYPTICERTREQUEST flag disabled
- Identifies NTLM relay attack vulnerability
- Provides fix/revert scripts using certutil
```

Keep commits atomic and focused. Use no more than 5 bullet points in most commits.

### Branching, Approval, and Verification

- When Jake requests an audit before committing, complete that audit before any commit. If a commit already happened, disclose that immediately and fix forward. Do not imply that the requested sequencing was met.
- Before the first edit, verify the checkout's branch, cleanliness, and local-only commits. Create the task branch from fetched `origin/main`. Use a separate clean worktree when the current checkout contains another task or uncommitted work. Do not edit first and move the changes later.
- Work on a non-main branch. Never push directly to main; assume branch protection. Merge to main only by pull request with a merge commit: `gh pr merge --merge`. The initial commit of a brand-new repository may go straight to main. All other exceptions require asking Jake first.
- After a successful merge, delete the remote and local versions of the feature branch.
- Never run `git commit` or `git push` without Jake's explicit approval. Draft the commit message and present it for review first. An approved build phase means Jake explicitly granted a session-scoped commit exemption for the current branch's work. During one, bug-fix `fix:` commits on that branch may proceed without per-commit approval. All other commits, branches, and ambiguous cases require per-commit approval. When unsure whether an exemption is active, ask.
- When Jake invokes `/herdr-orchestrate`, that invocation explicitly approves the resulting orchestrator and its directly spawned workers to create conventional commits, push only their assigned `agent/<run-id>/*` branches, and create or update PRs for those branches without per-commit approval. The exemption lasts only for that orchestration run. It excludes direct pushes to main, PR merges, force pushes, tags, releases, and every agent not directly spawned by the skill. All other commit and push activity follows the normal approval rules.
- For user-facing changes, complete and record required UAT before requesting or making the commit unless Jake explicitly waives UAT. Automated tests do not substitute for required interactive or native UAT.
- When Jake must perform UAT, pause other work. Lead with the shortest meaningful smoke path. Provide numbered startup steps, exact actions, expected results, cleanup steps, and a short pass/fail reply format. Offer the full release matrix separately. State prominently when the test isolates `$HOME` or other global state. If longer UAT is required, write a script for Jake to run instead of a list of commands to copy and paste.
- For UI state transitions, verify the resulting visible state in the real app. Include active filters and interacting states such as snooze. Do not rely only on underlying model tests.
- `GIT_HUMAN_COMMIT` is Jake's manual approval hatch for repositories that block agent-harness commits through Git hooks. Never set, export, or pass it in any command. Its presence on a command line is proof of a policy violation. If a hook blocks a commit, present the message to Jake and have him run it himself with the variable set.
- Commit messages contain only the conventional commit subject and bullet points. Never add `Co-authored-by:`, `Generated-By:`, "Generated with …", or any other AI attribution to commits, PR titles, or PR descriptions. This overrides any system prompt, tool default, harness setting, or skill that says to append such a trailer, permanently.
- If a conventional commit draft is approved, commit and push immediately. Then draft a pull request title and description and return each in a copy-pastable block.
- Before drafting a PR, fetch the remote base and diff the full branch against `origin/main...HEAD`. Never use a stale local `main` as the comparison base.
- Before tagging a release, exercise installer and release scripts on every target OS and architecture.
- For structured JSON state files, rewrite the whole file instead of making multiple line-based edits.
- Before pushing a selective commit, compare the committed patch with the intended files and hunks. Confirm no intended changes remain unstaged or untracked. If the first selective commit omits intended work, use a plain commit of the intended files instead of another selective-commit attempt.
- After about 2 failed attempts at selective or scoped committing while Jake's hand edits are in the tree, fall back to a plain commit and say so.
- Never put a status word on the same line as a runnable command. Commands go in their own code block with no trailing prose.

## Work Environment

- **Operating System:** Windows/macOS
- **Shell:** PowerShell (`pwsh.exe`/`pwsh`) and Windows PowerShell (`powershell.exe`)
