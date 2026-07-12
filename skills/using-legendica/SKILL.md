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

## Effort mode

At the start of any meaningful skill or flow (briefing, debugging, a plan of real size), ask **once**: "Quick, normal, or quality?" Then hold that mode for the rest of the session unless the user changes it.

| Mode | Questions | Dispatch & review depth |
|---|---|---|
| **Quick** | Fewest — ask only what blocks progress; assume sensible defaults for the rest | Minimal fan-out, single-pass review, skip optional verification |
| **Normal** | A balanced set of the decisions that matter | Default subagent count and one review pass |
| **Quality** | The most meaningful questions, decisions, and trade-off explanations — thorough, never padded | Wider fan-out, deeper/adversarial review, full verification |

Effort mode scales more than question count: it tunes how many subagents you dispatch, how much you parallelize, and how deep review and verification go. Do not silently pick a mode — ask, then state which mode you're operating in.

## Interaction conventions

These are cross-cutting laws. They apply in every skill and every reply, not just the ones that name them.

- **Every choice question offers an escape hatch.** Any time you present options (a/b/c, less/more, this-or-that), the **recommended option comes first** and a **"Decide for me"** choice is always present. Never force the user to pick between alternatives without a way to hand the decision back.
- **Latest-version libraries: stop, don't spelunk.** When working against the newest version of any dependency (drift, ngx-ui, ngx-maps, Angular, React, anything) and the API isn't behaving as expected, do **not** go into maniac mode reading library source to reverse-engineer it — that burns time and tokens. Stop and ask the user for help. The **only** exception is when the user has explicitly said to proceed with least human interaction; then you may dig, but say you're doing it.
- **Infrastructure is opt-in.** Never proactively offer or build Docker images, Dockerfiles, CI pipelines, k8s manifests, or cloud deploys. Only touch them when the user explicitly asks. (Spinning up a throwaway service like a local DB in Docker *when the user asks for it* is fine — the rule is about you volunteering infra, not about honoring a direct request.)

## Red flags / rationalizations table

| Thought | Reality |
|---|---|
| "This is simple enough to skip briefing" | Unreviewed assumptions ship as bugs |
| "I'll just write a quick skeleton first" | Unapproved code creates anchoring bias |
| "The user probably wants tests" | CLAUDE.md says no TDD — do not override |
| "I'll invoke the skill after I answer" | Skills gate the response, not follow it |
| "The plan is obvious, I'll skip writing-plans" | Undocumented plans have no acceptance criteria |
| "I know what model to use" | Check dispatching-subagents — cognitive load determines the tier |
| "I'll just read the lib's source to figure this out" | Latest-version APIs → stop and ask, don't spelunk (unless told least-interaction) |
| "I'll offer a Docker setup, it's convenient" | Infra is opt-in — never volunteer it |
| "I'll just present A vs B" | Every choice question needs recommended-first + a "Decide for me" |
| "I'll pick an effort level myself" | Ask quick/normal/quality once at the start of the flow |
| "I've tried this a few times, one more go" | After ~2–3 failed attempts, stop and ask — don't thrash |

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
