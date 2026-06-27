---
name: dispatching-subagents
description: "Use when work will be done by subagents - rules for which model each subagent role uses and how the orchestrator assigns work and collects results."
---

## Principle

Match model to cognitive load, not to importance. A task being critical does not mean it needs Opus — Sonnet handles well-scoped implementation work. Haiku handles cheap broad search. Reserve Opus for synthesis, judgment, and debugging.

## Model matrix

| Role | Model |
|---|---|
| Orchestrator | Opus |
| Developer (implementation) | Sonnet |
| Reviewer | Opus |
| Explorer (initial fan-out) | Haiku |
| Exploration synthesis | Opus |
| Debugger | Opus |
| Verifier | Sonnet |

Always name the role and model explicitly when dispatching. "Dispatch a Sonnet developer subagent" — not "dispatch an agent."

## Parallel dispatch

When tasks are independent (no output of task A feeds into task B), dispatch all of them in a single message with multiple Agent tool calls. Do not serialize work that can run concurrently.

## Two-tier exploration pattern

1. Dispatch multiple Haiku explorers in one batch — each gets a narrow search question and returns raw hits.
2. Collect all results in the Opus orchestrator.
3. Opus synthesizes before taking any action based on the findings.

Never act on raw Haiku output without synthesis. Never use Opus for the initial fan-out.

## Escalation rule

On repeated failure from a subagent, bump the model tier before retrying. Do not retry the same model unchanged. Sonnet failing twice → escalate to Opus for that task.

## Dispatch prompt rules

- Scope each dispatch prompt to one task. Include that task's full brief and relevant acceptance criteria.
- Pass large artifacts (specs, plans, existing files) as file references or quoted content — not as session history.
- Do not include the whole plan in every dispatch prompt.
