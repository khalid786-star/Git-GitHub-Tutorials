# Git Fetch

## Introduction
`git fetch` downloads commits, branches, and other updated references from a remote repository without merging those changes into your current branch.

## Syntax
```bash
git fetch
git fetch <remote>
git fetch <remote> <branch>
git fetch --all
git fetch --prune
```

## Examples
```bash
git fetch origin
git fetch origin main
git fetch --all
git fetch --prune
git log HEAD..origin/main --oneline
```

## Important Notes
- Fetch updates remote-tracking references such as `origin/main`.
- It does not automatically merge remote changes into your current branch.
- Use `git pull` when you want to fetch and integrate changes.
- `--prune` removes stale remote-tracking references.

## Practice Exercise
Fetch from origin, inspect new commits, and compare your local main branch with origin/main.
