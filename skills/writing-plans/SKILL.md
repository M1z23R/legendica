---
name: writing-plans
description: "Use when a briefing is approved and you need to turn the design and acceptance criteria into a detailed, task-by-task implementation plan."
---

## This framework is no-TDD

Verification steps check against acceptance criteria from the approved spec. They are never test-first. Do not write test steps. Do not reference TDD.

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
- **Verification** — one or more acceptance criteria from the spec that this task satisfies, checked by inspection or manual run (never by writing tests)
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
