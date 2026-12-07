# Git Rebase

## Introduction
`git rebase` moves or replays commits onto another base commit. It can create a linear project history.

## Syntax
```bash
git rebase <branch>
git rebase <base-branch>
git rebase --continue
git rebase --abort
git rebase --skip
```

## Examples
```bash
git switch feature-login
git rebase main
git rebase --continue
```

## Handling Conflicts
1. Resolve conflicts in the affected files.
2. Stage resolved files with `git add`.
3. Run `git rebase --continue`.
4. Use `git rebase --abort` to cancel the rebase.

## Important Notes
- Rebase rewrites commit history.
- Avoid rebasing commits that other people already depend on unless coordinated.
- Prefer merging when preserving the original branch history is important.

## Practice Exercise
Create a feature branch, make commits on both branches, and rebase the feature branch onto main.
