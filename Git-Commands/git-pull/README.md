# Git Pull

## Introduction
`git pull` retrieves updates from a remote repository and integrates them into the current local branch.

## Syntax
```bash
git pull
git pull <remote> <branch>
git pull --ff-only
git pull --rebase
```

## Examples
```bash
git pull origin main
git pull --ff-only origin main
git pull --rebase origin main
```

## Important Notes
- Pull normally performs a fetch followed by an integration step.
- Integration may use a fast-forward, merge, or rebase depending on configuration and options.
- `--ff-only` refuses to create a merge commit when fast-forward is impossible.
- Resolve conflicts carefully if integration stops because of conflicts.

## Practice Exercise
Fetch remote changes, inspect them, and pull updates into your local branch.
