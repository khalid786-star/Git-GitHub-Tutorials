# Git Cherry-Pick

## Introduction
`git cherry-pick` applies the changes introduced by an existing commit onto the current branch. It is useful when you need one specific change without merging an entire branch.

## Syntax
```bash
git cherry-pick <commit-id>
git cherry-pick <commit-id-1> <commit-id-2>
git cherry-pick --continue
git cherry-pick --abort
```

## Examples
```bash
git log --oneline
git cherry-pick abc1234
git cherry-pick abc1234 def5678
```

## Handling Conflicts
1. Open and resolve conflicted files.
2. Stage the resolved files using `git add`.
3. Run `git cherry-pick --continue`.

Use `git cherry-pick --abort` to cancel the operation.

## Important Notes
Cherry-picking creates a new commit on the current branch. It does not move or remove the original commit.

## Practice Exercise
Create two branches, make a commit on one branch, and cherry-pick that commit onto the other branch.
