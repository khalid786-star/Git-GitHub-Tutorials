# View Commit Details

## 1. Purpose

Display detailed information about a particular Git commit.

## 2. What It Is Used For

- View commit author and date.
- Read commit messages.
- Inspect files changed in a commit.
- Review added and removed lines.

## 3. Syntax

    git show <commit-id>
    git show --stat <commit-id>
    git show --format=fuller <commit-id>

## 4. Examples

    git show HEAD
    git show HEAD~1
    git show --stat HEAD
    git show --format=fuller HEAD

## 5. Output

Displays commit information, author details, date, commit message and changes.

