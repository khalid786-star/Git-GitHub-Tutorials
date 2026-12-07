# git-config

## Introduction

Git Config manages Git settings such as username, email, editor and default branch.

## Syntax

```
git config --global user.name "Your Name" git config --global user.email "you@example.com" git config --list
```

## Examples

```
git config --global user.name "Khalid" git config --global user.email "your-email@example.com" git config --global init.defaultBranch main git config --list --show-origin
```

## Practice Exercise

Configure your Git username and email, then verify them. Use the email associated with your GitHub account if appropriate.

## Notes

- Understand the command before executing it.
- Check Git status before making changes.
- Be careful with commands that modify or discard changes.
