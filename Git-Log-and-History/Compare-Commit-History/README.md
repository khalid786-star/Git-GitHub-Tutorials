# Compare Commit History

## 1. Purpose

Compare two commits to identify the differences between them.

## 2. What It Is Used For

- Identify changes between commits.
- Review modifications made over time.
- Understand differences between branches.

## 3. Syntax

    git diff <commit1> <commit2>
    git diff HEAD~1 HEAD
    git log <commit1>..<commit2>

## 4. Examples

    git diff HEAD~2 HEAD
    git diff main feature
    git log main..feature

## 5. Output

Displays the differences between the selected commits, including added and removed lines.

## 6. Steps

1. Open the Git repository.
2. Identify the two commits or branches to compare.
3. Execute the required comparison command.
4. Review the displayed differences.
