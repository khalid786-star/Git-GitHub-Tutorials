# Create a .gitignore File

A `.gitignore` file tells Git which files and folders should not be tracked.

## 1. Why Use .gitignore?

- Ignore unnecessary files.
- Avoid uploading sensitive files.
- Keep repositories clean.

## 2. Create .gitignore

Create a file named `.gitignore` in your project root.

## 3. Examples

```gitignore
node_modules/
.env
*.log
dist/
```

## 4. Important Commands

```bash
git status
git add .
git commit -m "Add gitignore"
```

**Note:** `.gitignore` does not automatically untrack files already committed.

## 5. Practice

1. Create a `.gitignore` file.
2. Add `node_modules/`.
3. Add `.env`.
4. Check your Git status.

## 6. Interview Questions

1. What is `.gitignore`?
2. Why do we use it?
3. Can `.gitignore` untrack an already committed file?

## Conclusion

`.gitignore` helps keep unwanted files out of your Git repository.