# Stage Multiple Files

## 1. Purpose

Add multiple selected files to the Git staging area.

## 2. What It Is Used For

- Stage specific files together.
- Select multiple changes for one commit.
- Avoid staging unrelated files.

## 3. Syntax

    git add <file1> <file2>
    git add <file1> <file2> <file3>

## 4. Examples

    git add index.html style.css
    git add README.md app.js package.json

## 5. Output

    Changes to be committed:
      new file:   index.html
      new file:   style.css

