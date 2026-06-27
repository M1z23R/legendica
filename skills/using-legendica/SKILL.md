---
name: using-legendica
description: "Use when starting any conversation - establishes how to find and use Legendica skills, requiring skill invocation before any response including clarifying questions."
---

## Invoke a skill before acting

Before writing any reply — including clarifying questions — check whether a Legendica skill applies. Invoke it if confidence is ~1% or higher. When in doubt, invoke.

Skill invocation is not optional. Proceeding without invoking when a skill applies is the most common failure mode.

## Skill ordering

The sequential workflow:

1. `briefing` — design + acceptance criteria
2. `writing-plans` — task-by-task plan
3. `executing-plans` — implementation
4. `code-review` — correctness and cleanup pass
5. `verification-before-completion` — verify all acceptance criteria pass
6. `finishing-a-branch` — merge, PR, or cleanup

Invoked on demand (not sequential stages):
- `using-git-worktrees` — when isolation is needed before starting work
- `systematic-debugging` — when something breaks during execution

Reference docs (consulted, not stages):
- `dispatching-subagents` — parallel dispatch rules; consult during `executing-plans`, not as its own step

Meta-skill:
- `writing-skills` — for authoring or editing skills themselves

Never skip to implementation skills without completing the process skills upstream.

## CLAUDE.md outranks skills

User instructions in CLAUDE.md are law. Skills operate within those constraints, never around them. This framework is explicitly **no-TDD** — do not write tests, do not propose test-first steps, do not mention TDD as an option.

## Red flags / rationalizations table

| Thought | Reality |
|---|---|
| "This is simple enough to skip briefing" | Unreviewed assumptions ship as bugs |
| "I'll just write a quick skeleton first" | Unapproved code creates anchoring bias |
| "The user probably wants tests" | CLAUDE.md says no TDD — do not override |
| "I'll invoke the skill after I answer" | Skills gate the response, not follow it |
| "The plan is obvious, I'll skip writing-plans" | Undocumented plans have no acceptance criteria |
| "I know what model to use" | Check dispatching-subagents — cognitive load determines the tier |

## Model policy

| Role | Model |
|---|---|
| Orchestrator | Opus |
| Developer (implementation) | Sonnet |
| Reviewer | Opus |
| Explorer (initial fan-out) | Haiku |
| Exploration synthesis | Opus |
| Debugger | Opus |
| Verifier | Sonnet |

The orchestrator (Opus) drives the process. Developer subagents (Sonnet) receive scoped task briefs. Haiku handles cheap broad searches; Opus synthesizes results before acting on them.
