# git-rebase

## Introduction

Git Rebase reapplies commits on top of another base commit to create a different project history.

## Syntax

```
git rebase branch-name git rebase --continue git rebase --abort
```

## Examples

```
git switch feature-login git rebase main git rebase --continue git rebase --abort git rebase -i HEAD~3
```

## Practice Exercise

Practise rebase on a separate test repository. Compare the history before and after rebase. Avoid rebasing shared published commits without team agreement.

## Notes

- Understand the command before executing it.
- Check Git status before making changes.
- Be careful with commands that modify or discard changes.
