# git-remote

## Introduction

Git Remote manages connections between your local repository and remote repositories such as GitHub.

## Syntax

```
git remote -v git remote add origin URL git remote remove origin
```

## Examples

```
git remote -v git remote add origin https://github.com/USERNAME/REPOSITORY.git git remote show origin git remote rename origin upstream git remote set-url origin URL
```

## Practice Exercise

Connect a test local repository to a GitHub repository and inspect its remote settings.

## Notes

- Understand the command before executing it.
- Check Git status before making changes.
- Be careful with commands that modify or discard changes.
