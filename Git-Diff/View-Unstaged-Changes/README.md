# View Unstaged Changes

## Purpose

Display modifications in tracked files that have not been added to the staging area.

## Syntax

```bash
git diff
git diff -- <filename>
```

## Examples

```bash
git diff
git diff -- index.html
```

## Steps

1. Modify an existing tracked file.
2. Do not stage the changes.
3. Run `git diff`.
4. Review the unstaged changes.
