# git-reset

## Introduction

Git Reset moves the current branch pointer and can change the staging area or working directory depending on the mode.

## Syntax

```
git reset --soft HEAD~1 git reset --mixed HEAD~1 git reset --hard HEAD~1
```

## Examples

```
git reset --soft HEAD~1 git reset --mixed HEAD~1 git reset HEAD filename git status
```

## Practice Exercise

Practise soft and mixed reset in a disposable test repository. Understand that hard reset can permanently discard uncommitted work.

## Notes

- Understand the command before executing it.
- Check Git status before making changes.
- Be careful with commands that modify or discard changes.
