# i-have-some-token-left

An Agent Skill for spending spare agent budget on small, high-confidence repository maintenance.

Use it when you want an agent to inspect a repo or folder, find the best cleanup or test-coverage opportunities, implement a bounded change, verify it, and prepare or publish a PR using the repository's local contribution instructions.

## What It Does

- Audits a repository or optional path for useful maintenance opportunities.
- Supports `cleanup`, `add-test`, and `audit` modes.
- Ranks opportunities before editing code.
- Works on up to three non-overlapping opportunities, using subagents when the host supports them.
- Keeps changes small, reviewable, and verification-oriented.
- Follows repo-local instructions such as `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, and contribution docs.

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

## Modes

`cleanup` removes dead code and improves obvious bad code while preserving public behavior. It should not intentionally change APIs, CLI behavior, UI behavior, request or response shapes, persistence semantics, validation rules, or error behavior.

`add-test` adds focused coverage for existing behavior. It should follow the repository's existing test style and avoid changing production code purely to make tests easier.

`audit` only reports ranked opportunities. It does not edit files or publish a PR.

## Expected Output

For an implementation run, the agent should report:

- Scope and mode used.
- Opportunities considered and selected.
- Changes made.
- Verification commands and results.
- Branch, commit, or PR link when available.

For `audit`, the agent should report ranked recommendations with confidence, rationale, expected verification, and next action.

## Safety Notes

This skill is intentionally conservative. It is meant for small maintenance PRs, not broad rewrites, dependency upgrades, formatting sweeps, or speculative architecture changes.

Review `SKILL.md` before installing any skill. This skill does not include executable scripts, but the agent using it may run repository commands such as tests, git operations, and PR tooling as part of the workflow.
