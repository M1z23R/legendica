# Legendica

Legendica is a lean, no-TDD Claude Code plugin that replaces test suites with explicit acceptance criteria as the correctness anchor. An Opus orchestrator reads a spec, decomposes it into tasks, and dispatches Sonnet, Haiku, or Opus subagents based on cognitive load — cheap fan-out searches go to Haiku, implementation to Sonnet, review and diagnosis to Opus — keeping cost proportional to difficulty without sacrificing quality.

## Skills

| Skill | Purpose |
|---|---|
| `using-legendica` | Entry point and dispatcher — orient and route to the right skill |
| `briefing` | Brainstorm the feature and elicit acceptance criteria |
| `writing-plans` | Translate a brief into a concrete, task-ordered spec |
| `dispatching-subagents` | Orchestration rules for choosing and launching subagents |
| `executing-plans` | Sonnet subagent that implements one plan task end-to-end |
| `code-review` | Opus reviewer gate that checks a diff against acceptance criteria |
| `verification-before-completion` | Checks the finished work against every acceptance criterion |
| `using-git-worktrees` | Spin up an isolated worktree before starting feature work |
| `finishing-a-branch` | Wrap up a branch — merge, PR, or cleanup decision |
| `systematic-debugging` | Diagnose a failure root cause before touching any code |
| `writing-skills` | Meta skill for authoring or editing Legendica skills |

## Model policy

| Role | Model | Rationale |
|---|---|---|
| Orchestrator | Opus | Spec decomposition and judgment calls require top-tier reasoning |
| Developer | Sonnet | Capable implementation at moderate cost |
| Reviewer | Opus | Deliberately a tier above the implementer to catch what it missed |
| Explorer | Haiku (fan-out) + Opus (synthesis) | Cheap parallel search; synthesis stays sharp |
| Debugger | Opus | Root-cause isolation is high-stakes reasoning |
| Verifier | Sonnet | Running builds and matching output to criteria is mechanical |

Principle: match model to cognitive load, not to importance.

## Acceptance-criteria spine

Acceptance criteria are elicited during `briefing`, locked into the spec by `writing-plans` as a non-negotiable section, and checked line-by-line by `verification-before-completion` before any branch is considered done. This criterion spine is the no-TDD correctness anchor — it makes the definition of done explicit and machine-checkable without maintaining a test suite.

Tests are **optional and opt-in** (never TDD). `briefing` asks once whether you want tests, defaulting to **no**. When you do, Legendica scopes them to "math-like" pure units — functions with enumerable input→expected-output cases. For anything a quick run of the app would already reveal (wiring, dependency injection, integration glue), it skips the test and verifies by running the application — the run is the check, not a duplicated test.
