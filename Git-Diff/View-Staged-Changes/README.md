# View Staged Changes

## Purpose

Display changes that have been added to the staging area but not yet committed.

## Syntax

```bash
git diff --staged
git diff --cached
```

## Examples

```bash
git add index.html
git diff --staged
git diff --cached
```

## Steps

1. Modify a tracked file.
2. Add the file using `git add`.
3. Run `git diff --staged`.
4. Review the staged changes.
