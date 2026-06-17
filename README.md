# i-have-some-token-left

An Agent Skill for spending spare agent budget on small, high-confidence repository maintenance.

Use it when you want an agent to inspect a repo or folder, find the best cleanup or test-coverage opportunities, implement a bounded change, verify it, and prepare or publish a PR using the repository's local contribution instructions.

## What It Does

- Audits a repository or optional path for useful maintenance opportunities.
- Supports `cleanup`, `add-test`, and `audit` modes.
- Looks for several candidate opportunities before selecting work.
- Ranks opportunities by priority, confidence, isolation, and verification cost.
- Writes audit notes for every run when local file writes are appropriate.
- Tracks each opportunity as identified, selected, fixed, deferred, blocked, or rejected.
- Works on up to three non-overlapping opportunities, using subagents when the host supports them.
- Keeps changes small, reviewable, and verification-oriented.
- Publishes a PR by default for implementation modes unless repo or user instructions prohibit it.
- Follows repo-local instructions such as `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, and contribution docs.

## Required Behavior

The skill uses a few hard gates to keep runs accountable:

- Before editing in `cleanup` or `add-test`, the agent must document candidate opportunities in the audit note.
- If the audit note cannot be written, the agent must include the full opportunity table in the final response.
- If fewer than three credible opportunities are found, the agent must document what it checked and why the list is short.
- For implementation modes, the agent must publish a PR after verification or explicitly mark publishing as blocked.
- If PR publishing is blocked, the agent must provide the blocker reason, current branch, changed files, suggested PR title, suggested PR body, and verification run.

## Install

This repository is a folder-based Agent Skill. The required file is [`SKILL.md`](SKILL.md).

Clone or copy this folder into the skills directory used by your agent. Keep the folder name as `i-have-some-token-left`, because the skill name in `SKILL.md` is expected to match the folder name.

Examples:

```bash
# Codex-style user skill directory
git clone https://github.com/<owner>/i-have-some-token-left.git ~/.codex/skills/i-have-some-token-left

# Project-local Agent Skills directory
git clone https://github.com/<owner>/i-have-some-token-left.git .agents/skills/i-have-some-token-left
```

For Claude, OpenClaw, Hermes, or another Agent Skills-compatible client, install the folder wherever that client discovers skills, or import the folder/zip if the client uses an import flow.

## Usage

Invoke the skill by name:

```text
i-have-some-token-left
i-have-some-token-left <path>
i-have-some-token-left --mode cleanup
i-have-some-token-left <path> --mode add-test
i-have-some-token-left <path> --mode audit
```

The path is optional. If no path is given, the skill uses the repository root.

If no mode is given, the agent inspects both cleanup and test opportunities, chooses the smallest high-confidence improvement, states the chosen mode, and proceeds.

The skill asks the agent to identify several candidate opportunities before selecting work. As a default heuristic, it looks for about 3-7 credible opportunities when the scoped code is large enough. If fewer than three exist, the agent should explain what it checked and why the list is short.

## Modes

`cleanup` removes dead code and improves obvious bad code while preserving public behavior. It should not intentionally change APIs, CLI behavior, UI behavior, request or response shapes, persistence semantics, validation rules, or error behavior.

`add-test` adds focused coverage for existing behavior. It should follow the repository's existing test style and avoid changing production code purely to make tests easier.

`audit` reports ranked opportunities and, when local file writes are appropriate, writes an audit note. It does not edit source files or publish a PR.

## Audit Notes

Audit notes are written here by default for every run when local file writes are appropriate:

```text
.agents/private/i-have-some-token-left/audits/YYYY-MM-DDTHHMMSSZ-audit.md
```

The note captures scope, mode, discovered repo instructions, verification commands, ranked opportunities, selected work, and risks. Each opportunity should have an ID, priority, mode, status, files, rationale, confidence, verification, and recommended action.

Priority labels:

- `P1`: high-confidence, low-risk, useful to do now.
- `P2`: useful, but lower impact, higher effort, or needs more verification.
- `P3`: speculative, nice-to-have, or too broad for the run.

Status labels:

- `identified`
- `selected`
- `fixed`
- `deferred`
- `blocked`
- `rejected`

These notes are working artifacts and should not be committed unless you explicitly ask the agent to include them.

## PR Behavior

For `cleanup` and `add-test`, the agent should publish a PR by default after verification unless repo-local instructions or user instructions explicitly prohibit it. If publishing is blocked by missing auth, remote, or PR tooling, the agent should leave a branch or patch plus a ready-to-use PR title and body.

## Expected Output

For an implementation run, the agent should report:

- Scope and mode used.
- Opportunities considered and selected.
- Audit note path, when one was written.
- Changes made.
- Verification commands and results.
- Branch, commit, or PR link when available.

For `audit`, the agent should report ranked recommendations with confidence, rationale, expected verification, and next action.

Every run should end with a compliance checklist covering audit documentation, opportunity count, status updates, verification, and PR state.

## Safety Notes

This skill is intentionally conservative. It is meant for small maintenance PRs, not broad rewrites, dependency upgrades, formatting sweeps, or speculative architecture changes.

Review `SKILL.md` before installing any skill. This skill does not include executable scripts, but the agent using it may run repository commands such as tests, git operations, and PR tooling as part of the workflow.
