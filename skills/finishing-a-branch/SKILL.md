---
name: finishing-a-branch
description: "Use when work has passed review and verification - merge, clean up the worktree, and wrap up the branch."
---

## Finishing a Branch

### Precondition gate

Do not proceed until both conditions are met:
- `code-review` returned **PASS** from the Opus reviewer.
- `verification-before-completion` shows every acceptance criterion as **PASS**.

If either condition is unmet, route back to the appropriate skill. Never finish while any criterion fails.

### Steps

1. **Summarize** — write a one-paragraph description of what changed and why, for the merge commit or PR body.
2. **Merge or PR** — follow the user's stated preference:
   - Direct merge: `git merge --no-ff <branch>` from the target branch.
   - Pull request: open a PR via `gh pr create` with the summary as the body.
3. **Remove the worktree** — if the branch lived in a worktree:
   ```
   git worktree remove <path>
   ```
4. **Delete the branch** — after the merge is confirmed:
   ```
   git branch -d <branch>
   ```
   Use `-D` only if the branch was intentionally abandoned (squash-merged, etc.).

| Red flag | Action |
|---|---|
| Acceptance criteria not all PASS | Stop — return to `verification-before-completion` |
| Code review not yet run | Stop — run `code-review` first |
| `git worktree remove` fails | Commit or stash unfinished work inside the worktree |
| User preference for merge vs PR not stated | Ask before merging |
