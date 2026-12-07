# Git Revert

## Introduction
`git revert` creates a new commit that reverses the changes introduced by an earlier commit. It is generally safer than rewriting shared history.

## Syntax
```bash
git revert <commit-id>
git revert HEAD
git revert --no-edit <commit-id>
git revert --continue
git revert --abort
```

## Examples
```bash
git log --oneline
git revert HEAD
git revert abc1234
```

## Important Notes
- Revert preserves existing commit history.
- It creates a new commit.
- Reverting a merge commit requires selecting the appropriate mainline parent with `-m`.
- Conflicts may need to be resolved before continuing.

## Practice Exercise
Create a test commit, revert it, and inspect both commits using `git log --oneline`.
