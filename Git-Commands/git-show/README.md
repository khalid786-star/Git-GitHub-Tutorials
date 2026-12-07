# Git Show

## Introduction
`git show` displays information about Git objects, especially commits. It is commonly used to inspect commit details and changes.

## Syntax
```bash
git show
git show <commit-id>
git show --stat <commit-id>
git show --name-only <commit-id>
git show <commit-id>:<file-path>
```

## Examples
```bash
git show
git show HEAD
git show HEAD --stat
git show HEAD --name-only
git show HEAD:README.md
```

## Important Notes
- `HEAD` refers to the current commit.
- `--stat` summarizes changed files and line counts.
- `--name-only` lists affected file names.
- `<commit>:<path>` displays a file as it existed in that commit.

## Practice Exercise
Inspect your latest commit and identify which files it changed.
