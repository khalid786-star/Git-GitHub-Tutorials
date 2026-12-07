# Rename a Git Branch

Git allows you to change the name of an existing branch.

## 1. Why Rename Branches?

- Correct spelling mistakes.
- Use meaningful branch names.
- Maintain naming consistency.

## 2. Rename the Current Branch

```bash
git branch -m <new-name>
```

## 3. Rename Another Branch

```bash
git branch -m <old-name> <new-name>
```

## 4. Example

```bash
git branch -m old-feature new-feature
```

## 5. Practice

1. Create a branch named `test`.
2. Rename it to `testing`.
3. List branches to verify the change.

## 6. Interview Questions

1. How do you rename a branch?
2. What does `git branch -m` do?
3. Can you rename your current branch?

## Conclusion

Renaming branches makes your project easier to understand and manage.
