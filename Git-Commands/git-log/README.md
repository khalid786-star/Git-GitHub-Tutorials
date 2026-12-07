# Git Log

## Introduction
`git log` displays the commit history of a repository. It helps developers understand when changes were made and who made them.

## Syntax
```bash
git log
git log --oneline
git log --graph --oneline
git log -n 5
git log --author="<name>"
git log -- <file-name>
```

## Examples
```bash
git log
git log --oneline
git log --graph --oneline --all
git log -5
git log -- README.md
```

## Important Notes
- Each commit has a unique commit hash.
- `--oneline` provides a compact history.
- `--graph` displays branch and merge relationships.
- `--all` includes history reachable from all references.

## Practice Exercise
Display the last five commits and inspect the history of a specific README file.
