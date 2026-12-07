# Git Branch

## Introduction
The `git branch` command is used to create, list, rename, and delete branches. Branches allow developers to work on features independently without directly changing the main development branch.

## Syntax
```bash
git branch
git branch <branch-name>
git branch -a
git branch -r
git branch -d <branch-name>
git branch -D <branch-name>
git branch -m <new-name>
```

## Examples
```bash
git branch
git branch feature-login
git branch -a
git branch -d feature-login
git branch -m old-name new-name
```

## Important Notes
- `git branch` lists local branches.
- `git branch -a` lists local and remote-tracking branches.
- `-d` safely deletes a merged branch.
- `-D` force-deletes a branch.
- Creating a branch does not automatically switch to it.

## Practice Exercise
Create a branch named `practice-branch`, list all branches, rename it, and delete it after switching away from it.
