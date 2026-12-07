# View Remote URL

## 1. Purpose

Display the URLs configured for remote repositories.

## 2. What It Is Used For

- Check the connected GitHub repository.
- Verify remote fetch and push URLs.
- Identify configured remote names.

## 3. Syntax

    git remote -v
    git remote get-url <remote-name>
    git remote show <remote-name>

## 4. Examples

    git remote -v
    git remote get-url origin
    git remote show origin

## 5. Output

    origin  https://github.com/user/project.git (fetch)
    origin  https://github.com/user/project.git (push)

