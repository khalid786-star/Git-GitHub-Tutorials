# Reset Soft

## 1. Purpose

Move the current branch to a selected commit while keeping changes staged.

## 2. What It Is Used For

- Undo a commit without losing its changes.
- Keep changes in the staging area.
- Prepare changes for a new commit.

## 3. Syntax

    git reset --soft <commit-id>
    git reset --soft HEAD~1

## 4. Examples

    git reset --soft HEAD~1
    git reset --soft abc123

## 5. Output

    Changes to be committed:
    M README.md

## 6. Steps

1. Identify the commit to return to.
2. Run git reset --soft.
3. Check the staged changes using git status.
4. Create a new commit if required.
