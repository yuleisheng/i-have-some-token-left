---
name: i-have-some-token-left
description: Opportunistic repository maintenance workflow. Use when the user invokes "i-have-some-token-left" or asks an agent to spend spare budget finding and implementing small, high-confidence cleanup or test-coverage improvements, optionally scoped to a path and mode cleanup, add-test, or audit, then document ranked opportunities, verify, and publish or prepare a PR following repo-local instructions.
---

# I Have Some Token Left

Use this skill to turn spare agent time into a small, reviewable maintenance PR.

## Required Decision Rules

Treat these as hard gates, not preferences.

- Before editing files in `cleanup` or `add-test`, document candidate opportunities in the audit note. If the audit note cannot be written, include the full opportunity table in the final response instead.
- Do not stop after the first plausible opportunity. Aim for 3-7 credible candidates when the scope supports it. If fewer than three are found, document the search surfaces checked and why no more credible opportunities were found.
- If the audit note path cannot be written, the final response must include the full audit table using the same fields as the audit note: ID, priority, mode, status, files, rationale, confidence, verification, and recommended action.
- For implementation modes, PR publishing is required by default after verification. If publishing is prohibited or unsafe, mark publishing as blocked and include the blocker reason, current branch, changed files, suggested PR title, suggested PR body, and verification run.
- Finish every run with the final compliance checklist.

## Invocation

Accept these forms:

```text
i-have-some-token-left
i-have-some-token-left <path>
i-have-some-token-left --mode cleanup
i-have-some-token-left <path> --mode add-test
i-have-some-token-left [path] --mode audit
```

- Treat `path` as optional. If omitted, use the repository root.
- Respect a scoped path, but allow conventional tests, fixtures, or docs outside that path when they directly verify or explain scoped code.
- If `--mode` is omitted, inspect both cleanup and test opportunities, choose the smallest high-confidence improvement, state the chosen mode, and proceed. If the prompt asks only to inspect or recommend, use `audit`.

## Modes

### cleanup

Make behavior-preserving cleanup changes. Do not intentionally change user-visible or externally callable behavior such as APIs, CLI output, UI behavior, request or response shapes, persistence semantics, validation rules, or error behavior.

Prefer:

- Removing clearly unused imports, variables, functions, files, fixtures, and dependencies.
- Deleting unreachable branches, duplicated conditions, stale compatibility shims, and redundant wrappers when usage checks are convincing.
- Simplifying obvious bad code, such as needless indirection, repeated logic, inverted conditionals, or confusing names, when the result is easier to verify.
- Updating nearby tests only when needed to reflect unchanged behavior or removed dead paths.

Avoid broad refactors, style-only churn, dependency upgrades, large formatting diffs, generated files, vendored code, and deletions that require guesswork.

### add-test

Add focused test coverage for existing behavior.

Prefer:

- Untested behavior with clear user impact, bug risk, or recent change risk.
- Boundary cases, error paths, integration edges, serialization, permission checks, and previously implicit contracts.
- The repository's existing test framework, fixtures, naming style, and assertion style.
- Small production-code testability improvements only when they are locally useful outside tests too, such as injecting a clock, random source, or dependency already treated as a boundary.

Avoid weakening production code, exporting internals solely for tests, adding runtime flags only for tests, overusing snapshots, sleeping in tests, or building elaborate test harnesses for a small gain.

### audit

Do not edit source files. Produce a ranked list of opportunities with priority, mode, scope, rationale, confidence, expected verification, and recommended next action.

Write an audit note by default when local file writes are appropriate:

```text
.agents/private/i-have-some-token-left/audits/YYYY-MM-DDTHHMMSSZ-audit.md
```

Use UTC for the timestamp. If writing a local note is not appropriate for the host environment, return the audit in the final response instead. Do not commit audit notes unless the user explicitly asks.

## Workflow

1. Read repo-local instructions before changing code. Include files such as `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, contribution guides, and package-specific instructions when present.
2. Confirm scope, mode, current branch, and dirty worktree. Do not overwrite unrelated user changes.
3. Discover the stack and cheap verification commands from package metadata, scripts, CI config, and existing tests.
4. Inspect the requested path or repository root using fast search tools. For cleanup, check references before deleting. For add-test, inspect nearby tests and coverage signals when available.
5. Identify several candidate opportunities before selecting work. As a default heuristic, look for about 3-7 credible opportunities when the scope is large enough. If fewer than three credible opportunities exist, record what surfaces were checked and why the list is short.
6. Rank opportunities by priority, impact, confidence, isolation, and verification cost.
7. Write or update an audit note for every run when local file writes are appropriate. Use it as the coordination record, not as a committed artifact by default. If the note cannot be written, continue only if the full audit table will be included inline in the final response.
8. Select up to three non-overlapping opportunities. Prefer one excellent small opportunity over three mediocre ones.
9. If the host supports subagents or parallel workers, delegate up to three workstreams, one opportunity each. If not, execute sequentially. The coordinator remains responsible for final integration, review, and verification.
10. Implement narrowly. Keep diffs small enough that a reviewer can understand the PR quickly.
11. Update the audit note as work proceeds. Mark each opportunity as `identified`, `selected`, `fixed`, `deferred`, `blocked`, or `rejected`.
12. Run focused verification first, then broader checks when cheap and relevant. If a check cannot run or fails for an unrelated existing reason, record the command and evidence.
13. For implementation modes, publish a PR by default after verification unless repo-local instructions or the user explicitly prohibit publishing, or publishing is impossible because auth, remote, or PR tooling is unavailable. If publishing is blocked, leave a branch or patch plus a ready-to-use PR title and body.

## Opportunity Ranking

Aim for enough candidates to make prioritization meaningful. Do not stop at the first decent idea unless the scoped code is genuinely small.

Use these priority labels:

- `P1`: high-confidence, low-risk, useful to do now.
- `P2`: useful, but lower impact, higher effort, or needs more verification.
- `P3`: speculative, nice-to-have, or too broad for this run.

Use these status labels:

- `identified`: found but not selected yet.
- `selected`: chosen for this run.
- `fixed`: implemented and verified or verification attempted.
- `deferred`: worth considering later.
- `blocked`: could not proceed due to missing context, tooling, auth, or unsafe risk.
- `rejected`: investigated and intentionally not worth doing.

## Audit Notes

Create audit notes at:

```text
.agents/private/i-have-some-token-left/audits/YYYY-MM-DDTHHMMSSZ-audit.md
```

Use this shape:

```markdown
# i-have-some-token-left audit

Scope:
Mode:
Timestamp:
Repo instructions found:
Verification commands discovered:
Short-list rationale:

## Ranked Opportunities

| ID | Priority | Mode | Status | Files | Rationale | Confidence | Verification | Recommended action |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| O1 | P1 | add-test | selected | path/to/file | Missing edge coverage | High | test command | Add focused test |

## Selected Work

- O1:

## Notes / Risks
```

Document all credible opportunities in the audit note, including deferred or rejected ones. If an opportunity is fixed, update its status to `fixed` and record the verification result. If fewer than three opportunities were identified, explain the constrained scope or search surfaces checked in `Notes / Risks`.

If the audit note exists only for coordination, leave it uncommitted and mention the path in the final response. If the user asks for a persistent audit artifact, include it in the commit or PR. If the audit note cannot be written, include the full opportunity table in the final response rather than a summary.

## Delegation Contract

When delegating, give each worker:

- The mode, scope, and single selected opportunity.
- The relevant repo-local instructions already discovered.
- Files or commands to inspect first.
- The expected output: summary, files changed, verification run, residual risk, and any blocker.

Do not let workers choose overlapping files unless the coordinator explicitly sequences the work. Review every worker diff before integrating.

## PR Standard

Follow repository conventions for branch names, commits, PR title, and PR body. For implementation modes, publish a PR by default unless repo-local instructions or the user explicitly prohibit it. If no convention exists, use a clear maintenance title and include:

- Summary of changes.
- Why the opportunity was selected.
- Verification commands and results.
- Any skipped checks or residual risks.

Do not publish a PR for audit mode, empty diffs, or changes that fail relevant verification without a clear explanation. If PR publishing is impossible due to auth, remote, or tooling, report the blocker and provide the exact branch, commit, title, and body needed to publish manually.

## Blocked PR Handoff

When implementation mode produces changes but PR publishing is blocked, report:

- Blocker reason.
- Current branch.
- Changed files.
- Suggested PR title.
- Suggested PR body.
- Verification commands and results.

## Final Response

Report:

- Scope and mode used.
- Opportunities considered and selected.
- Audit note path when one was written.
- Changes made or, in audit mode, ranked recommendations.
- Verification performed.
- Branch, commit, or PR link when available.

End with this compliance checklist:

- Audit documented: path or inline full table.
- Opportunities considered: count.
- Opportunity statuses updated: yes or no.
- Verification run: command or not run with reason.
- PR: published, not applicable for audit, or blocked with reason.
