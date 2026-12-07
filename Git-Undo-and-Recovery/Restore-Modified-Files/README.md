# Restore Modified Files

## 1. Purpose

Restore modified files to their previous committed state.

## 2. What It Is Used For

- Discard unwanted modifications.
- Restore a tracked file.
- Recover a file from a specific commit.

## 3. Syntax

    git restore <filename>
    git restore --source=<commit-id> <filename>

## 4. Examples

    git restore README.md
    git restore --source=HEAD~1 README.md

## 5. Output

The selected file is restored to the requested version.

## 6. Steps

1. Check modified files using git status.
2. Identify the file to restore.
3. Run the appropriate restore command.
4. Verify the result using git status.

Warning: Restoring a file can discard its uncommitted changes.
