# Fetch Changes

## 1. Purpose

Download updates from a remote repository without automatically merging them into the current branch.

## 2. What It Is Used For

- Check remote repository updates.
- Download new commits and branch information.
- Review changes before merging them.

## 3. Syntax

    git fetch
    git fetch origin
    git fetch origin <branch-name>
    git fetch --all

## 4. Examples

    git fetch
    git fetch origin
    git fetch origin main
    git fetch --all

## 5. Output

    From https://github.com/user/project
       abc123..def456  main -> origin/main

## 6. Steps

1. Open the local repository.
2. Execute git fetch.
3. Review the downloaded changes.
4. Merge or rebase the changes when required.
