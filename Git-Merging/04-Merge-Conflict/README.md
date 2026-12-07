# Merge Conflict

## 1. Purpose

Understand a merge conflict that occurs when Git cannot automatically combine changes.

## 2. What It Is Used For

- Identify conflicting changes.
- Understand why automatic merging failed.
- Locate files that require manual resolution.

## 3. Syntax

    git merge <branch-name>
    git status
    git diff

## 4. Examples

    git switch main
    git merge feature
    git status
    git diff

## 5. Output

    CONFLICT (content): Merge conflict in README.md
    Automatic merge failed; fix conflicts and then commit the result.

## 6. Steps

1. Switch to the target branch.
2. Merge the source branch.
3. Check the conflict message.
4. Run git status to identify conflicted files.
