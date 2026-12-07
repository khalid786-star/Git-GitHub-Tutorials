# Recover Using Reflog

## 1. Purpose

Use Git reflog to find previous positions of HEAD and recover commits or branch states.

## 2. What It Is Used For

- Find recently visited commits.
- Recover commits after resetting a branch.
- Restore a previous branch position.

## 3. Syntax

    git reflog
    git reflog --oneline
    git reset --hard <commit-id>

## 4. Examples

    git reflog
    git reflog --oneline
    git reset --hard HEAD@{2}

## 5. Output

Displays recent HEAD movements, including commit IDs and actions.

## 6. Steps

1. Run git reflog.
2. Find the required previous commit.
3. Copy its commit ID.
4. Verify the commit before recovering it.
5. Use git reset only when you intend to move the current branch back.
