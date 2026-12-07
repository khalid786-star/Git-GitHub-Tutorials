# git-rm

## Introduction

Git Rm removes files from Git tracking and can also remove them from the working directory.

## Syntax

```
git rm filename git rm --cached filename
```

## Examples

```
git rm old-file.txt git rm --cached config.txt git status git commit -m "Remove unwanted file"
```

## Practice Exercise

Create and commit a test file, remove it using git rm and inspect the staged deletion. Practise --cached separately.

## Notes

- Understand the command before executing it.
- Check Git status before making changes.
- Be careful with commands that modify or discard changes.
