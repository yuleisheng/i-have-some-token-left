---
name: i-have-some-token-left
description: Opportunistic repository maintenance workflow. Use when the user invokes "i-have-some-token-left" or asks an agent to spend spare budget finding and implementing small, high-confidence cleanup or test-coverage improvements, optionally scoped to a path and mode cleanup, add-test, or audit, then verify and prepare or publish a PR following repo-local instructions.
---

# I Have Some Token Left

Use this skill to turn spare agent time into a small, reviewable maintenance PR.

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

Do not edit source files. Produce a ranked list of opportunities with mode, scope, rationale, confidence, expected verification, and recommended next action.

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
5. Identify top opportunities. Rank by impact, confidence, isolation, and verification cost.
6. Write an audit note for `audit` mode, non-trivial scans, or delegated workstreams when local file writes are appropriate. Use it as the coordination record, not as a committed artifact by default.
7. Select up to three non-overlapping opportunities. Prefer one excellent small opportunity over three mediocre ones.
8. If the host supports subagents or parallel workers, delegate up to three workstreams, one opportunity each. If not, execute sequentially. The coordinator remains responsible for final integration, review, and verification.
9. Implement narrowly. Keep diffs small enough that a reviewer can understand the PR quickly.
10. Run focused verification first, then broader checks when cheap and relevant. If a check cannot run or fails for an unrelated existing reason, record the command and evidence.
11. Prepare a PR when changes are complete. Publish it when the host has git, remote, and PR tooling access and the user has not forbidden publishing. Otherwise leave the branch or patch plus a ready-to-use PR title and body.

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

## Ranked Opportunities

1. Title
   Mode:
   Files:
   Rationale:
   Confidence:
   Verification:
   Recommended action:

## Selected Work

## Notes / Risks
```

If the audit note exists only for coordination, leave it uncommitted and mention the path in the final response. If the user asks for a persistent audit artifact, include it in the commit or PR.

## Delegation Contract

When delegating, give each worker:

- The mode, scope, and single selected opportunity.
- The relevant repo-local instructions already discovered.
- Files or commands to inspect first.
- The expected output: summary, files changed, verification run, residual risk, and any blocker.

Do not let workers choose overlapping files unless the coordinator explicitly sequences the work. Review every worker diff before integrating.

## PR Standard

Follow repository conventions for branch names, commits, PR title, and PR body. If no convention exists, use a clear maintenance title and include:

- Summary of changes.
- Why the opportunity was selected.
- Verification commands and results.
- Any skipped checks or residual risks.

Do not publish a PR for audit mode, empty diffs, or changes that fail relevant verification without a clear explanation.

## Final Response

Report:

- Scope and mode used.
- Opportunities considered and selected.
- Audit note path when one was written.
- Changes made or, in audit mode, ranked recommendations.
- Verification performed.
- Branch, commit, or PR link when available.
