# Git Checkout

## Introduction
The `git checkout` command is used to switch between branches and restore files from a commit. Modern Git also provides `git switch` and `git restore` for these separate tasks.

## Syntax
```bash
git checkout <branch-name>
git checkout -b <new-branch>
git checkout <commit-id>
git checkout -- <file-name>
```

## Examples
```bash
git checkout main
git checkout -b feature-login
git checkout abc1234
git checkout -- index.html
```

## Important Notes
- `-b` creates and switches to a new branch.
- Checking out a commit directly can put HEAD in detached HEAD state.
- `git checkout -- <file>` discards unstaged changes in that file.
- Prefer `git switch` for branch switching and `git restore` for restoring files.

## Practice Exercise
Create a branch using checkout, switch back to main, and inspect the current branch using `git branch`.
