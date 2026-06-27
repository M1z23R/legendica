---
name: code-review
description: "Use when changes are implemented and before marking work complete - dispatches an Opus reviewer subagent against the diff."
---

## Code Review

Gather the full diff for the task (staged changes, branch diff, or explicit file list).

Dispatch the `reviewer` agent using **Opus** — the reviewer is deliberately a tier above the Sonnet implementer to catch what the implementer missed. Pass the diff, the task description, and the acceptance criteria as context.

The reviewer's responsibilities:
- Check correctness and risk against the task's acceptance criteria.
- Flag logic errors, edge cases, security issues, and regressions.
- Return a verdict: **PASS** or a numbered must-fix list (no code edits — findings only).

The orchestrator routes every must-fix item back to the developer subagent (Sonnet), who applies fixes and re-submits the diff.

Repeat the review loop until the reviewer returns **PASS**. Only then proceed to `verification-before-completion`.

| Red flag | Action |
|---|---|
| Reviewer edits code directly | Reject — re-prompt: findings only |
| Diff missing acceptance criteria context | Attach spec section before dispatching |
| Loop runs > 3 rounds without PASS | Escalate to user; something structural is wrong |
