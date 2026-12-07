# Git Status

## Introduction
`git status` displays the state of the working directory and staging area. It helps you identify untracked, modified, staged, and deleted files.

## Syntax
```bash
git status
git status -s
git status -sb
git status --ignored
```

## Examples
```bash
git status
git status --short
git status -sb
git status --ignored
```

## Important Notes
- Untracked files are not yet tracked by Git.
- Modified files have changes not yet staged.
- Staged changes are prepared for the next commit.
- A clean working tree has no pending changes.

## Practice Exercise
Create a file, modify it, stage it, and inspect the status after each operation.
