# Reset Mixed

## 1. Purpose

Move the current branch to a selected commit and reset the staging area while keeping working-directory changes.

## 2. What It Is Used For

- Unstage previously staged changes.
- Move the branch to an earlier commit.
- Keep file modifications in the working directory.

## 3. Syntax

    git reset --mixed <commit-id>
    git reset <commit-id>
    git reset HEAD

## 4. Examples

    git reset --mixed HEAD~1
    git reset HEAD~1
    git reset HEAD

## 5. Output

    Unstaged changes after reset:
    M README.md

## 6. Steps

1. Check the current repository status.
2. Select the target commit.
3. Run git reset --mixed.
4. Check the staging area using git status.
