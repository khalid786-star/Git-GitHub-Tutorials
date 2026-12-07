# Remove Remote

## 1. Purpose

Remove a configured remote repository connection from a local Git repository.

## 2. What It Is Used For

- Remove an unused remote.
- Disconnect a local repository from a remote.
- Clean up remote configurations.

## 3. Syntax

    git remote remove <remote-name>
    git remote -v

## 4. Examples

    git remote remove origin
    git remote -v

## 5. Output

No output is displayed when the remote is successfully removed.

## 6. Steps

1. View configured remotes using git remote -v.
2. Identify the remote to remove.
3. Execute git remote remove.
4. Verify the remaining remotes.
