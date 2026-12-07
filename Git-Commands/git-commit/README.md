# Git Commit

## Purpose

Save staged changes as a new commit in the local Git repository.

## Syntax

```bash
git commit -m "message"
git commit
git commit --amend
git commit --amend -m "new message"
```

## Examples

```bash
git commit -m "Add login page"
git commit
git commit --amend
git commit --amend -m "Update login page"
```

## Steps

1. Stage your changes using `git add`.
2. Create a commit using `git commit -m`.
3. Verify the commit using `git log`.
