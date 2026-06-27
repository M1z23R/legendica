---
name: writing-plans
description: "Use when a briefing is approved and you need to turn the design and acceptance criteria into a detailed, task-by-task implementation plan."
---

## Testing policy (no-TDD, tests opt-in)

The default is no tests — verification steps check against the acceptance criteria from the approved spec. Tests are never test-first; this is not TDD.

Honor the spec's `## Testing` line:

- `Testing: none` → write no test steps at all.
- `Testing: <named units>` → add test steps ONLY for those named pure units (deterministic input → expected-output cases). For everything else — wiring, dependency injection, integration glue, does-it-render — do not write a test; verify by running the application. If a quick run would catch the problem, that run is the verification, not a test.

## Step 1 — Map the file structure

Before defining any task, list every file that will be created or modified. Group by layer (e.g., model, handler, service, UI component). This map is the skeleton the tasks hang on.

## Step 2 — Right-size tasks

Each task is the smallest unit that is:

- Independently reviewable
- Has its own named deliverable (a file, a type, an endpoint, a component)

Too large = hard to review. Too small = meaningless commit. When in doubt, split.

## Step 3 — Task format

Every task must contain:

- **Files** — exact paths to be created or modified
- **Interfaces block** — what this task consumes (exact names from prior tasks) and produces (exact names for later tasks)
- **Action steps** — numbered, imperative, concrete
- **Verification** — one or more acceptance criteria from the spec that this task satisfies, checked by inspection or manual run. Add a test step only when the spec's `## Testing` line names this task's unit and it is a pure input→output function
- **Commit** — a short commit message for the task's deliverable

## No Placeholders rule

No TBD. No TODO. No "figure out later." If something is unclear, resolve it now or go back to briefing.

## Acceptance Criteria section

Copy the acceptance criteria verbatim from the spec into the plan as `## Acceptance Criteria`. Tasks must map to at least one criterion each. Criteria not covered by any task are a gap — fix the plan.

## Self-review

Before saving, verify: does every acceptance criterion appear in at least one task's Verification field? If not, add a task or expand an existing one.

## Save location

`docs/<plan-dir>/<YYYY-MM-DD>-<feature>.md`

## Terminal handoff

Invoke `executing-plans`.
