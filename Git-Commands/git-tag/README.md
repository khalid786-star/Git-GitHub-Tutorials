# git-tag

## Introduction

Git Tag creates and manages labels for specific points in repository history, often used for releases.

## Syntax

```
git tag tag-name git tag -a tag-name -m "message" git push origin --tags
```

## Examples

```
git tag git tag v1.0.0 git tag -a v1.1.0 -m "Version 1.1.0" git show v1.1.0 git push origin --tags git tag -d v1.0.0
```

## Practice Exercise

Create an annotated release tag, inspect it and practise pushing tags to a test remote.

## Notes

- Understand the command before executing it.
- Check Git status before making changes.
- Be careful with commands that modify or discard changes.
