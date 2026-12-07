# Push Local Repository

## 1. Purpose

Upload local repository commits to a remote GitHub repository.

## 2. What It Is Used For

- Publish local commits.
- Back up project changes on GitHub.
- Share development work.

## 3. Syntax

    git remote add origin <repository-url>
    git push -u origin <branch-name>
    git push origin <branch-name>

## 4. Examples

    git remote add origin https://github.com/user/project.git
    git push -u origin main
    git push origin main

## 5. Output

    branch 'main' set up to track 'origin/main'

## 6. Steps

1. Create a repository on GitHub.
2. Connect the local repository to GitHub.
3. Stage and commit your files.
4. Push the local branch.
5. Verify the uploaded files on GitHub.
