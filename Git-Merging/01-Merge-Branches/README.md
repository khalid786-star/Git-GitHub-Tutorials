# Merge Branches

## 1. Purpose

Combine changes from one Git branch into another branch.

## 2. What It Is Used For

- Integrate feature branches into the main branch.
- Combine development work.
- Bring changes from different branches together.

## 3. Syntax

    git switch <target-branch>
    git merge <source-branch>

## 4. Examples

    git switch main
    git merge feature

## 5. Output

    Updating abc123..def456
    Fast-forward
    README.md | 2 ++

## 6. Steps

1. Switch to the target branch.
2. Execute the merge command with the source branch.
3. Review the merge result.
