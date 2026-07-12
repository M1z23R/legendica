---
name: writing-skills
description: "Use when creating or editing a Legendica skill - the required shape and conventions every skill must follow."
---

## Writing Legendica Skills

### File location

```
skills/<name>/SKILL.md
```

The folder name is kebab-case and must match the `name` field in frontmatter exactly.

### Required frontmatter

```yaml
---
name: skill-name-kebab
description: "Use when <specific trigger condition> - <one-line summary of what the skill does>."
---
```

- `name` — kebab-case, matches the folder.
- `description` — always starts with "Use when"; this is the trigger string shown in the skill picker. Write it so any agent reading it can decide at a glance whether to invoke this skill.

### Body conventions

- Concise and imperative. Write steps as commands, not suggestions.
- Avoid prose padding. Every sentence must carry a decision or action.
- Where the skill dispatches a subagent, name the agent role AND its model explicitly. Example: "dispatch the `reviewer` agent using **Opus**."
- Include a red-flags table (two columns: Red flag | Action) wherever a skill has known failure modes or common misuse patterns.
- Do not add test-first steps. Legendica is a no-TDD framework. Correctness is verified via acceptance criteria and `verification-before-completion`, not unit tests.
- Any step that presents choices must follow the question-format law: **recommended option first**, and a **"Decide for me"** option always present. Never author a skill that forces a bare a/b/c pick.
- Do not have a skill volunteer Docker, CI, or other infrastructure. Infra is opt-in — see `using-legendica` → Interaction conventions.
- If a skill opens a meaningful flow, it names the effort-mode step (quick/normal/quality) up front rather than assuming a level.

### Inline vs. subagent

| Situation | Choice |
|---|---|
| Simple lookup, formatting, single-file edit | Act inline (no subagent needed) |
| Code review, debugging, deep analysis | Dispatch a subagent; use Opus for high-stakes reasoning |
| Parallelizable implementation tasks | Dispatch multiple Sonnet subagents with isolated worktrees |

Match the model to the cognitive load: Opus for reviewer/debugger roles, Sonnet for implementer/verifier roles.

### Self-review checklist before committing a new skill

- [ ] Folder name matches `name` frontmatter (kebab-case).
- [ ] `description` starts with "Use when".
- [ ] Every dispatched subagent has a named role and an explicit model.
- [ ] No test-first or TDD steps present.
- [ ] Red-flags table included if the skill has known failure modes.
- [ ] Every choice-presenting step has recommended-first ordering and a "Decide for me" option.
- [ ] No skill-initiated Docker/CI/infra suggestions.
- [ ] Body is imperative and concise — no filler sentences.
