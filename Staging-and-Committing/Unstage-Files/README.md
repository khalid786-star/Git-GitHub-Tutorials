# Unstage Files

## 1. Purpose

Remove files from the staging area without deleting their changes from the working directory.

## 2. What It Is Used For

- Correct staging mistakes.
- Remove selected files from the next commit.
- Keep file modifications in the working directory.

## 3. Syntax

    git restore --staged <filename>
    git restore --staged .

## 4. Examples

    git add index.html
    git restore --staged index.html
    git status

## 5. Output

    Changes not staged for commit:
      modified:   index.html

