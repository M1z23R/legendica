---
name: briefing
description: "Use when the user wants to build, design, or change something - turns an idea into an approved design with explicit acceptance criteria before any implementation."
---

## HARD GATE

No implementation. No code. No scaffolding. Not a single file touched until the design AND acceptance criteria are explicitly approved by the user.

## Step 0 — Pick the effort mode

Ask once: "Quick, normal, or quality?" This sets how many questions you ask and how deep you go for the rest of this flow. See `using-legendica` → Effort mode. Hold the chosen mode through the whole briefing; do not silently assume one.

## Step 1 — Explore project context

Read the existing codebase, docs, and any referenced specs before asking questions. Come prepared, not blank.

## Step 2 — Ask clarifying questions

Ask one question at a time. Prefer multiple-choice options. Scale the number of questions to the effort mode from Step 0. Stop when you have enough to propose approaches.

Every choice question follows the format law: the **recommended option first**, and a **"Decide for me"** option always present so the user can hand the decision back. Never present bare alternatives with no escape hatch.

## Step 3 — Propose approaches

Present 2–3 distinct approaches. For each: name it, state the trade-offs in one sentence, say whether it is recommended and why. List the recommended one first and include a "Decide for me" option. Ask the user to pick one before moving forward.

If any approach would introduce Docker, CI, or other infrastructure, do not assume it — infra is opt-in (see `using-legendica`). Ask whether the user wants it rather than baking it into the recommended path.

## Step 4 — Design walkthrough

Present the approved approach in logical sections (e.g., data model, API surface, UI flow). Get explicit approval on each section before moving to the next. "Looks good" counts; silence does not.

## Step 5 — Acceptance criteria (REQUIRED)

Elicit explicit, testable acceptance criteria. Do not complete the briefing until they exist in this form:

- Each criterion is a checkbox item
- Each criterion is observable (passes/fails without ambiguity)
- Together they cover every approved section of the design

Refuse to proceed if the user tries to skip this step. Restate why: acceptance criteria are what the executor checks against — without them, "done" is undefined.

## Step 6 — Testing decision (default: NO)

Ask once: "Do you want any tests for this? Default is no — correctness is anchored by the acceptance criteria." Phrase it so that no answer, or any hesitation, means no tests.

Tests in Legendica are optional, opt-in, and never test-first (this is not TDD). When the user does want tests, they are allowed **only for "math-like" pure units** — functions with deterministic, enumerable input → expected-output cases.

Skip writing a test whenever successfully running the application would be a sufficient test. Tests are only worth writing for pure input→output logic that a run wouldn't exhaustively cover.

Record the outcome in the spec as a `## Testing` line:

- `Testing: none` (the default), or
- `Testing: <named pure functions/units>` — list exactly which units get input→output tests, and nothing else.

## Step 7 — Write the spec

Save to `docs/<spec-dir>/<YYYY-MM-DD>-<topic>-design.md`. The spec must include:

- A summary of the chosen approach
- The full approved design
- A `## Acceptance Criteria` section with the checkbox list verbatim
- A `## Testing` line recording the Step 6 decision

## Terminal state

Invoke `writing-plans` and ONLY `writing-plans`. The briefing is done; the next step is the plan.
