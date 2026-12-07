# Track Remote Branch

## 1. Purpose

Connect a local branch to a remote branch so Git can track its upstream branch.

## 2. What It Is Used For

- Track remote branch updates.
- Simplify future push and pull commands.
- Connect existing local and remote branches.

## 3. Syntax

    git branch --track <local-branch> origin/<remote-branch>
    git branch --set-upstream-to=origin/<remote-branch> <local-branch>
    git branch -vv

## 4. Examples

    git branch --track feature-login origin/feature-login
    git branch --set-upstream-to=origin/main main
    git branch -vv

## 5. Output

    feature-login abc123 [origin/feature-login] Add login feature

## 6. Steps

1. Fetch remote branch information.
2. Create a tracking branch or configure an existing local branch.
3. Verify tracking information using git branch -vv.
