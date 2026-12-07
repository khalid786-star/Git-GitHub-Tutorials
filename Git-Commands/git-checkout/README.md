# Git Checkout

## Purpose

Switch between branches or restore files from a previous version.

## Syntax

```bash
git checkout <branch-name>
git checkout -b <new-branch>
git checkout -- <filename>
git checkout <commit-id> -- <filename>
```

## Examples

```bash
git checkout main
git checkout -b feature-login
git checkout -- index.html
git checkout abc123 -- index.html
```
