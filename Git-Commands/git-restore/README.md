# git-restore

## Introduction

Git Restore restores working-tree files or removes files from the staging area.

## Syntax

```
git restore filename git restore --staged filename
```

## Examples

```
git restore index.html git restore --staged index.html git restore --source=HEAD~1 filename
```

## Practice Exercise

Modify a tracked file, restore its working-tree version and practise unstaging a file. Remember that restoring can discard changes.

## Notes

- Understand the command before executing it.
- Check Git status before making changes.
- Be careful with commands that modify or discard changes.
