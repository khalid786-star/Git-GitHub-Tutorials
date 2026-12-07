# Unstage Changes

## 1. Purpose

Remove changes from the staging area without discarding modifications in the working directory.

## 2. What It Is Used For

- Unstage a file before committing.
- Correct accidentally staged files.
- Prepare selected changes for a commit.

## 3. Syntax

    git restore --staged <filename>
    git restore --staged .
    git reset HEAD <filename>

## 4. Examples

    git restore --staged README.md
    git restore --staged .
    git reset HEAD index.html

## 5. Output

    Changes not staged for commit:
    M README.md

## 6. Steps

1. Stage changes using git add.
2. Identify the file to unstage.
3. Run git restore --staged.
4. Check the result using git status.
