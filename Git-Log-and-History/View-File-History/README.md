# View File History

## 1. Purpose

Display the commit history of a specific file.

## 2. What It Is Used For

- Track changes made to a file.
- Identify commits that modified a file.
- Inspect previous versions.
- Follow file history after renaming.

## 3. Syntax

    git log -- <filename>
    git log --follow -- <filename>
    git log -p -- <filename>

## 4. Examples

    git log -- README.md
    git log --follow -- index.html
    git log -p -- app.py

## 5. Output

Displays the commits associated with the selected file. The -p option also displays the changes introduced by each commit.

