# Compare Files

## Purpose

Compare changes in a specific file between different versions.

## Syntax

```bash
git diff -- <filename>
git diff <commit1> <commit2> -- <filename>
```

## Examples

```bash
git diff -- index.html
git diff HEAD~1 HEAD -- index.html
```

## Steps

1. Select the file you want to compare.
2. Run the appropriate Git Diff command.
3. Review the differences.
