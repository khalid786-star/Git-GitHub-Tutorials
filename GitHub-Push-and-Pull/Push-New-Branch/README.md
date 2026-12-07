# Push New Branch

## 1. Purpose

Publish a newly created local branch to a remote GitHub repository.

## 2. What It Is Used For

- Upload feature branches.
- Share new development work.
- Set up remote branch tracking.

## 3. Syntax

    git switch -c <branch-name>
    git push -u origin <branch-name>

## 4. Examples

    git switch -c feature-dashboard
    git push -u origin feature-dashboard

## 5. Output

    branch 'feature-dashboard' set up to track 'origin/feature-dashboard'

## 6. Steps

1. Create a new local branch.
2. Make and commit your changes.
3. Push the branch using git push -u.
4. Verify the branch on GitHub.
