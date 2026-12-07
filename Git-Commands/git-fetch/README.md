# git-fetch

## Introduction

Git Fetch downloads updates from a remote repository without automatically merging them into your current branch.

## Syntax

```
git fetch git fetch remote-name git fetch --all
```

## Examples

```
git fetch origin git fetch --all git fetch --prune git log HEAD..origin/main --oneline
```

## Practice Exercise

Fetch updates from origin and inspect the remote-tracking branch before merging.

## Notes

- Understand the command before executing it.
- Check Git status before making changes.
- Be careful with commands that modify or discard changes.
