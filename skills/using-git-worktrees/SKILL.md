---
name: using-git-worktrees
description: "Use when running parallel subagents or isolating risky work - create and manage git worktrees so concurrent work does not collide."
---

## Using Git Worktrees

### When to use a worktree

- Parallel developer subagents working on independent tasks — each needs its own checkout to avoid commit races and index conflicts.
- Risky or exploratory changes that should not touch the main working tree until reviewed.

### Commands

Create:
```
git worktree add <path> -b <branch>
```
Example: `git worktree add ../feature-auth -b feature/auth`

List:
```
git worktree list
```

Remove (after work is merged or abandoned):
```
git worktree remove <path>
```

### One branch per worktree rule

Each worktree must be on its own branch. Two worktrees cannot share a branch — Git enforces this and will error.

### Parallel subagent pattern

When dispatching multiple Sonnet developer subagents in parallel:
1. Create one worktree per agent before dispatching.
2. Pass each agent its assigned `<path>` as its working directory.
3. Agents commit to their own branch independently — no race conditions on the index.
4. Collect results, run `code-review` and `verification-before-completion` per branch.
5. Hand cleanup to `finishing-a-branch`.

| Red flag | Action |
|---|---|
| Two agents share a working directory | Stop — create separate worktrees before continuing |
| `git worktree remove` fails (unclean) | Commit or stash inside the worktree first |
| Branch name already exists | Use a unique suffix (`-v2`, task ID, etc.) |
