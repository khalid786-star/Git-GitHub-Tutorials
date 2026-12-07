# Delete a Git Branch

Git allows you to delete branches that are no longer needed.

## 1. Why Delete Branches?

- Remove completed feature branches.
- Keep the repository organized.
- Avoid unnecessary branches.

## 2. Syntax

```bash
git branch -d <branch-name>
```

## 3. Example

```bash
git branch -d feature-login
```

To force-delete an unmerged branch:

```bash
git branch -D feature-login
```

**Note:** Make sure you do not need the branch before deleting it.

## 4. Practice

1. Create a test branch.
2. Switch to another branch.
3. Delete the test branch.

## 5. Interview Questions

1. How do you delete a branch?
2. What is the difference between `-d` and `-D`?
3. Can you delete the branch you are currently using?

## Conclusion

Deleting unused branches helps maintain a clean repository.
