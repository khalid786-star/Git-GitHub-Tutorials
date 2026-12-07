# Git Switch

## Introduction
`git switch` is the modern Git command for switching branches. It provides a clearer alternative to using `git checkout` for branch operations.

## Syntax
```bash
git switch <branch-name>
git switch -c <new-branch>
git switch -
git switch --detach <commit-id>
```

## Examples
```bash
git switch main
git switch -c feature-login
git switch -
git switch --detach HEAD~1
```

## Important Notes
- `-c` creates and switches to a new branch.
- `-` switches to the previously checked-out branch.
- `--detach` enters detached HEAD state.
- Git may prevent switching if local changes would be overwritten.

## Practice Exercise
Create a feature branch with `git switch -c`, move between branches, and return to main.
