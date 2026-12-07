# Git Reflog

## Introduction
`git reflog` records updates to local references such as HEAD. It can help recover commits after certain accidental resets, rebases, or branch changes.

## Syntax
```bash
git reflog
git reflog --all
git reflog show <branch>
git reflog -n 10
```

## Examples
```bash
git reflog
git reflog --all
git reflog -n 10
git show HEAD@{1}
```

## Important Notes
- Reflog is local to your repository.
- It is not a replacement for remote backups.
- Reflog entries eventually expire and unreachable objects may be garbage-collected.
- Inspect a commit before attempting recovery.

## Practice Exercise
Create a commit, record the reflog, make a controlled reset in a test repository, and locate the earlier commit.
