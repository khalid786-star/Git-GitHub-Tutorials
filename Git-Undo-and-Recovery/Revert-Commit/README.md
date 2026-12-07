# Revert Commit

## 1. Purpose

Undo the changes introduced by a commit by creating a new commit.

## 2. What It Is Used For

- Safely undo an earlier commit.
- Preserve existing commit history.
- Reverse changes already shared with others.

## 3. Syntax

    git revert <commit-id>
    git revert HEAD
    git revert --no-edit <commit-id>

## 4. Examples

    git revert HEAD
    git revert abc123
    git revert --no-edit HEAD

## 5. Output

    [main abc123] Revert "Add login feature"

## 6. Steps

1. Identify the commit to undo.
2. Run git revert with its commit ID.
3. Resolve conflicts if Git reports any.
4. Complete the revert.
5. Verify the new commit using git log.
