# Reset Hard

## 1. Purpose

Move the current branch to a selected commit and discard tracked changes from the working directory and staging area.

## 2. What It Is Used For

- Discard staged changes.
- Discard unstaged changes to tracked files.
- Move the current branch to an earlier commit.

## 3. Syntax

    git reset --hard <commit-id>
    git reset --hard HEAD

## 4. Examples

    git reset --hard HEAD~1
    git reset --hard HEAD

## 5. Output

    HEAD is now at abc123 Previous commit

## 6. Steps

1. Check the current changes using git status.
2. Identify the commit you want to return to.
3. Run the reset command.
4. Check the repository using git status.

Warning: This can permanently discard uncommitted tracked changes.
