# Rename Remote

## 1. Purpose

Change the name of an existing remote repository connection.

## 2. What It Is Used For

- Rename a remote connection.
- Organize multiple remote repositories.
- Use meaningful remote names.

## 3. Syntax

    git remote rename <old-name> <new-name>
    git remote -v

## 4. Examples

    git remote rename origin upstream
    git remote -v

## 5. Output

    upstream  https://github.com/user/project.git (fetch)
    upstream  https://github.com/user/project.git (push)

## 6. Steps

1. Check the existing remote names.
2. Select the remote to rename.
3. Execute git remote rename.
4. Verify the updated remote name.
