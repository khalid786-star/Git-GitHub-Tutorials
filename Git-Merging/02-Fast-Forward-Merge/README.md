# Fast-Forward Merge

## 1. Purpose

Move the current branch pointer forward when its history can directly include another branch.

## 2. What It Is Used For

- Merge branches with a linear history.
- Integrate changes without creating a merge commit.
- Keep commit history simple.

## 3. Syntax

    git switch <target-branch>
    git merge <source-branch>

## 4. Examples

    git switch main
    git merge feature

## 5. Output

    Updating abc123..def456
    Fast-forward

## 6. Steps

1. Switch to the target branch.
2. Ensure the target branch has no separate new commits.
3. Merge the source branch.
4. Git moves the target branch pointer forward.
