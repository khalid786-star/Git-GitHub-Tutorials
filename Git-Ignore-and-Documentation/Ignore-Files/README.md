# Ignore Files in Git

Git allows you to ignore specific files using `.gitignore`.

## 1. Why Ignore Files?

- Prevent unnecessary files from being tracked.
- Protect sensitive information.
- Keep repositories organized.

## 2. Ignore Specific Files

Add these patterns to `.gitignore`:

```gitignore
.env
secret.txt
debug.log
config.local.js
```

## 3. Check Git Status

```bash
git status
```

Ignored, untracked files matching these patterns will not appear as normal untracked files.

## 4. Practice

1. Create a file named `secret.txt`.
2. Add `secret.txt` to `.gitignore`.
3. Run `git status`.
4. Check whether Git ignores the file.

## 5. Interview Questions

1. How do you ignore a specific file?
2. Can Git ignore multiple files?
3. Does `.gitignore` remove tracked files?

## Conclusion

Use `.gitignore` patterns to prevent unwanted files from being tracked.