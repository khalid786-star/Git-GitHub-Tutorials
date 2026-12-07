# Three-Way Merge

## 1. Purpose

Combine two branches using their common ancestor commit and the latest commits from both branches.

## 2. What It Is Used For

- Merge branches with separate development histories.
- Combine independent changes.
- Create a merge commit.

## 3. Syntax

    git switch <target-branch>
    git merge <source-branch>
    git log --graph --oneline --all

## 4. Examples

    git switch main
    git merge feature
    git log --graph --oneline --all

## 5. Output

    Merge made by the 'ort' strategy.
    README.md | 2 ++

## 6. Steps

1. Switch to the target branch.
2. Merge the source branch.
3. Git finds the common ancestor.
4. Git combines the changes.
5. Git creates a merge commit when required.
