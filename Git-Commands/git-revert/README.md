# git-revert

## Introduction

Git Revert creates a new commit that reverses the changes introduced by an earlier commit.

## Syntax

```
git revert commit-id git revert --no-edit commit-id
```

## Examples

```
git log --oneline git revert abc1234 git revert --no-edit abc1234 git status
```

## Practice Exercise

Create a commit, identify its actual commit ID and revert it. Verify the new commit in git log.

## Notes

- Understand the command before executing it.
- Check Git status before making changes.
- Be careful with commands that modify or discard changes.
