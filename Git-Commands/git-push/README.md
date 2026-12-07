# Git Push

## Introduction
`git push` sends local commits to a remote repository such as GitHub.

## Syntax
```bash
git push
git push <remote> <branch>
git push -u <remote> <branch>
git push --all <remote>
git push --tags
```

## Examples
```bash
git push origin main
git push -u origin feature-login
git push --tags
```

## Important Notes
- Commit your changes before pushing.
- `-u` sets the upstream branch for future push and pull operations.
- A push may be rejected if the remote contains changes you do not have locally.
- Avoid force-pushing shared branches unless you understand the consequences.

## Practice Exercise
Create a feature branch, commit a change, push it to GitHub, and verify the branch online.
