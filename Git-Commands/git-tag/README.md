# Git Tag

## Purpose

Create and manage tags that identify important points in repository history, such as software releases.

## Syntax

```bash
git tag
git tag <tag-name>
git tag -a <tag-name> -m "message"
git tag -d <tag-name>
git push origin <tag-name>
```

## Examples

```bash
git tag
git tag v1.0.0
git tag -a v1.0.0 -m "First release"
git tag -d v1.0.0
git push origin v1.0.0
```
