# Git Restore

## Purpose

Restore working directory files or remove files from the staging area.

## Syntax

```bash
git restore <filename>
git restore .
git restore --staged <filename>
git restore --source=<commit-id> <filename>
```

## Examples

```bash
git restore index.html
git restore .
git restore --staged index.html
git restore --source=HEAD~1 index.html
```
