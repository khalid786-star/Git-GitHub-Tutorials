# Create and Switch Branch

Git allows you to create a new branch and switch to it using a single command.

## 1. Why Use This Command?

- Saves time.
- Creates a branch.
- Switches to the new branch immediately.

## 2. Syntax

```bash
git checkout -b <branch-name>
```

## 3. Example

```bash
git checkout -b feature-login
```

Modern alternative:

```bash
git switch -c feature-login
```

## 4. Verify

```bash
git branch
```

## 5. Practice

1. Create a branch named `feature-home`.
2. Check your current branch.
3. Create another branch using `git switch -c`.

## 6. Interview Questions

1. How do you create and switch branches together?
2. What does `git checkout -b` do?
3. What is `git switch -c`?

## Conclusion

These commands create a branch and switch to it in one step.
