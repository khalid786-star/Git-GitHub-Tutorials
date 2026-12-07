# Compare Commits

## Purpose

Compare two commits to identify the differences between them.

## Syntax

```bash
git diff <commit1> <commit2>
git diff HEAD~1 HEAD
```

## Examples

```bash
git diff abc123 def456
git diff HEAD~1 HEAD
```

## Steps

1. Find the commit IDs using `git log`.
2. Select the two commits to compare.
3. Run the `git diff` command.
4. Review the displayed changes.
