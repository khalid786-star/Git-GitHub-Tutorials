# Resolve Merge Conflict

## 1. Purpose

Resolve conflicting changes manually so Git can complete a merge.

## 2. What It Is Used For

- Choose which changes to keep.
- Combine changes from different branches.
- Complete a merge after conflicts occur.

## 3. Syntax

    git status
    git add <filename>
    git commit

## 4. Examples

    git status
    git add README.md
    git commit -m "Resolve merge conflict"

## 5. Output

    [main abc123] Resolve merge conflict

## 6. Steps

1. Open the conflicted file.
2. Find the conflict markers.
3. Edit the file and keep the correct content.
4. Remove all conflict markers.
5. Save the file.
6. Stage the resolved file using git add.
7. Complete the merge using git commit.
