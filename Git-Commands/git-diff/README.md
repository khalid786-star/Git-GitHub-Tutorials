# Git Diff

## Introduction
`git diff` displays differences between versions of files. It helps developers review modifications before staging or committing.

## Syntax
```bash
git diff
git diff --staged
git diff --cached
git diff <commit-1> <commit-2>
git diff -- <file-name>
```

## Examples
```bash
git diff
git add index.html
git diff --staged
git diff HEAD
git diff HEAD~1 HEAD
git diff -- index.html
```

## Important Notes
- `git diff` displays unstaged changes.
- `git diff --staged` displays staged changes.
- `git diff HEAD` compares the working tree and staging area against HEAD.
- `git diff` does not modify files.

## Practice Exercise
Modify a file, inspect unstaged changes, stage it, and inspect staged changes.
