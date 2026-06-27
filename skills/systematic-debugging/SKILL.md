---
name: systematic-debugging
description: "Use when code breaks or a verification fails for a non-obvious reason - a disciplined diagnose-before-fixing workflow."
---

## Systematic Debugging

**STOP.** Resist the urge to make random changes. One untargeted edit that accidentally masks a symptom is harder to undo than the original bug.

### Workflow

1. **Reproduce** — confirm the failure is deterministic. Note exact error message, stack trace, or observable mismatch.
2. **Hypothesize** — list candidate root causes, ranked by likelihood.
3. **Gather evidence** — test ONE hypothesis at a time (add a log, inspect a value, narrow the scope). Do not fix yet.
4. **Confirm root cause** — you have found it when evidence rules out all other hypotheses and directly explains the symptom.
5. **Apply minimal fix** — change only what the root cause demands. No opportunistic refactors.
6. **Re-run verification** — hand off to `verification-before-completion` to confirm the criterion now passes.

### When to dispatch a subagent

For hard cases (non-reproducible, deep concurrency, unfamiliar subsystem), dispatch the `debugger` agent using **Opus**. Pass it: the full error, the reproduction steps, and the hypotheses already ruled out. The debugger diagnoses and returns a root-cause explanation plus a targeted fix — it does not rewrite unrelated code.

| Red flag | Action |
|---|---|
| Fix applied without confirmed root cause | Revert — repeat steps 2–4 |
| Same symptom returns after fix | Root cause was wrong — start fresh hypothesis list |
| No reproduction after 3 attempts | Mark as environment-dependent; document and escalate |
