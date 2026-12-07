# git-cherry-pick

## Introduction

Git Cherry-Pick applies the changes introduced by a specific commit onto the current branch.

## Syntax

```
git cherry-pick commit-id git cherry-pick --continue git cherry-pick --abort
```

## Examples

```
git log --oneline git cherry-pick abc1234 git cherry-pick --continue git cherry-pick --abort
```

## Practice Exercise

Create two branches, make a commit on one branch and apply that commit to another using its actual commit ID.

## Notes

- Understand the command before executing it.
- Check Git status before making changes.
- Be careful with commands that modify or discard changes.
