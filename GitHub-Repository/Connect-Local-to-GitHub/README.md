# Connect Local Repository to GitHub

## 1. Purpose

Connect an existing local Git repository to a GitHub repository.

## 2. What It Is Used For

- Publish local projects on GitHub.
- Upload local commits.
- Synchronize local and remote repositories.

## 3. Syntax

    git remote add origin <repository-url>
    git branch -M main
    git push -u origin main

## 4. Examples

    git remote add origin https://github.com/user/project.git
    git branch -M main
    git push -u origin main

## 5. Output

    branch 'main' set up to track 'origin/main'

## 6. Steps

1. Create an empty repository on GitHub.
2. Copy its HTTPS URL.
3. Add the GitHub repository as origin.
4. Set the branch name to main if required.
5. Push the local branch to GitHub.
6. Verify the uploaded files.
