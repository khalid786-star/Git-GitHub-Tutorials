# Git Merge

## Purpose

Combine changes from one branch into the current branch.

## Syntax

```bash
git merge <branch-name>
git merge --no-ff <branch-name>
git merge --abort
```

## Examples

```bash
git merge feature-login
git merge --no-ff feature-login
git merge --abort
```

## Steps

1. Switch to the branch that should receive the changes.
2. Run `git merge <branch-name>`.
3. Resolve conflicts if they occur.
4. Complete the merge if required.
