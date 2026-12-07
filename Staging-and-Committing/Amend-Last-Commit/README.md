# Amend Last Commit

## 1. Purpose

Modify the most recent Git commit.

## 2. What It Is Used For

- Update the last commit message.
- Include additional staged changes in the previous commit.
- Correct mistakes in the latest commit.

## 3. Syntax

    git commit --amend
    git commit --amend -m "New commit message"

## 4. Examples

    git add README.md
    git commit --amend -m "Update project documentation"

## 5. Output

    [main abc1234] Update project documentation

