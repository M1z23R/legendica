---
name: verification-before-completion
description: "Use when about to claim any work is done - checks the result against the spec's explicit acceptance criteria, one by one."
---

## Verification Before Completion

Load the `## Acceptance Criteria` section from the task spec. If no such section exists, halt and ask the orchestrator to define criteria before proceeding.

Dispatch the `verifier` agent using **Sonnet**. Pass it the criteria list and the relevant build/run commands. The verifier runs each check and returns a per-criterion result table:

| Criterion | Status | Evidence |
|---|---|---|
| AC-1: ... | PASS / FAIL | command output, observation |
| AC-2: ... | PASS / FAIL | ... |

Work is **NOT done** while any criterion shows FAIL.

- Route failures to `executing-plans` (if the fix is implementation work) or `systematic-debugging` (if the failure is unexpected).
- Re-run verification after each fix cycle until the full table is green.

**This skill is the no-TDD correctness anchor.** Acceptance criteria replace unit tests — each criterion is a verifiable, observable outcome. If the spec's `## Testing` line names any pure units, the verifier also runs those tests and adds them as extra rows in the table; they supplement the criteria, never replace them.

| Red flag | Action |
|---|---|
| Spec has no Acceptance Criteria section | Stop — ask for criteria before verifying |
| Verifier cannot run the build/binary | Fix the environment before re-dispatching |
| Criteria are ambiguous ("works correctly") | Ask orchestrator to sharpen before running |

When every criterion shows PASS, invoke the `finishing-a-branch` skill to complete the work.
