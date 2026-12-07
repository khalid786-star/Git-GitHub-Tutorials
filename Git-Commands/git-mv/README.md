# Git Mv

## Introduction
`git mv` moves or renames a tracked file and stages the change for the next commit.

## Syntax
```bash
git mv <source> <destination>
```

## Examples
```bash
git mv old-name.txt new-name.txt
git mv README.md Documentation/README.md
git status
git diff --cached
```

## Important Notes
- The source file must exist.
- The destination directory must exist.
- Git detects renames when comparing snapshots; internally, Git tracks file content rather than a separate rename object.
- Commit the staged change to record it in repository history.

## Practice Exercise
Rename a tracked file using `git mv`, inspect the staged changes, and commit the rename.
