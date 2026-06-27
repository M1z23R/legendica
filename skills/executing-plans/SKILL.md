---
name: executing-plans
description: "Use when implementing an approved plan task-by-task by dispatching Sonnet developer subagents."
---

## Walk the plan one task at a time

Do not dispatch multiple implementation tasks at once unless the plan explicitly marks them as independent and they share no file-level dependency. When in doubt, serialize.

## Dispatch a fresh developer subagent per task

Each task gets a fresh Sonnet developer subagent. The dispatch prompt contains:

- The task's files, interfaces, and action steps from the plan
- The specific acceptance criteria this task must satisfy
- Any artifacts (types, interfaces, file content) produced by prior tasks that this task consumes

Do not include the full plan. Do not include session history. Keep the prompt scoped to one task.

## After each task: invoke code-review

Route the task's output through the `code-review` skill before marking the task complete.

- Review passes → check off the task, continue to the next.
- Review fails → route specific findings back to the same Sonnet developer subagent for fixes, or invoke `systematic-debugging` if the failure indicates a structural problem.

## Track progress

Maintain a running checklist against the plan's task list. Mark each task complete only after its code-review passes.

## No test steps

There are no test steps anywhere in this process. Verification means checking deliverables against acceptance criteria — by inspection, by running the app, or by reviewing the output. Not by writing tests.

## Terminal state

When all tasks are checked off, invoke `verification-before-completion` before declaring the plan done.
