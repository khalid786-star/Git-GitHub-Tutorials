# Pull Request Workflow

## 1. Purpose

Understand how to propose, review and integrate changes using GitHub pull requests.

## 2. What It Is Used For

- Submit code for review.
- Collaborate with developers.
- Discuss proposed changes.
- Integrate approved changes into another branch.

## 3. Syntax

    git switch -c <branch-name>
    git add .
    git commit -m "<message>"
    git push -u origin <branch-name>

## 4. Examples

    git switch -c feature-login
    git add .
    git commit -m "Add login feature"
    git push -u origin feature-login

## 5. Output

GitHub displays a Compare & pull request option for the pushed branch when applicable.

## 6. Steps

1. Create a feature branch.
2. Make your code changes.
3. Stage and commit the changes.
4. Push the branch to GitHub.
5. Open the repository on GitHub.
6. Create a pull request.
7. Review and merge the pull request after approval.
