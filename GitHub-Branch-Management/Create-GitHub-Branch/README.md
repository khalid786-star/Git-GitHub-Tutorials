# Create GitHub Branch

## 1. Purpose

Create a new branch in a GitHub repository.

## 2. What It Is Used For

- Develop new features separately.
- Fix bugs without directly changing main.
- Organize collaborative development.

## 3. Syntax

    git switch -c <branch-name>
    git push -u origin <branch-name>

## 4. Examples

    git switch -c feature-login
    git push -u origin feature-login

## 5. Output

    Switched to a new branch 'feature-login'
    branch 'feature-login' set up to track 'origin/feature-login'

## 6. Steps

1. Open your local repository.
2. Create a new branch.
3. Push the branch to GitHub.
4. Open GitHub and verify the new branch.
