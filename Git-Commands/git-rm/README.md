# Git Rm

## Introduction
`git rm` removes tracked files from the working tree and stages their deletion.

## Syntax
```bash
git rm <file>
git rm -r <directory>
git rm --cached <file>
git rm -f <file>
```

## Examples
```bash
git rm old-file.txt
git rm -r old-folder
git rm --cached config.txt
git status
```

## Important Notes
- `git rm` stages the deletion.
- `--cached` removes a file from Git tracking but keeps the local file.
- `-r` removes a directory recursively.
- `-f` forces removal when Git detects changes that would otherwise prevent it.

## Practice Exercise
Create a test file, track it, remove it with `git rm`, and inspect the staged deletion.
