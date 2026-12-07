# Remove Files from Staging

## 1. Purpose

Remove a file from the staging area while keeping its changes in the working directory.

## 2. What It Is Used For

- Correct staging mistakes.
- Exclude files from the next commit.
- Keep modifications without deleting them.

## 3. Syntax

    git restore --staged <filename>
    git status

## 4. Examples

    git add index.html
    git restore --staged index.html
    git status

## 5. Output

    Changes not staged for commit:
      modified:   index.html

