# Ignore Folders in Git

Git allows you to ignore entire folders using `.gitignore`.

## 1. Why Ignore Folders?

- Avoid tracking generated files.
- Reduce unnecessary repository content.
- Keep the project clean.

## 2. Ignore Folders

Add these patterns to `.gitignore`:

```gitignore
node_modules/
dist/
build/
.cache/
```

## 3. Ignore a Folder by Name

```gitignore
logs/
```

This ignores directories named `logs` at any level.

## 4. Practice

1. Create a folder named `temp`.
2. Add `temp/` to `.gitignore`.
3. Run `git status`.
4. Check whether Git ignores it.

## 5. Interview Questions

1. How do you ignore a folder?
2. What does `node_modules/` mean?
3. How do you ignore multiple folders?

## Conclusion

Folder patterns in `.gitignore` help prevent unnecessary directories from being tracked.