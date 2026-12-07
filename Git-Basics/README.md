# Git Basics – Complete Tutorial

Learn Git step by step, from beginner to advanced concepts.

## Table of Contents

1. Introduction to Git
2. What is Version Control?
3. Types of Version Control
4. Git vs GitHub
5. Git Architecture
6. Git Repository
7. Working Directory
8. Staging Area
9. Local Repository
10. Remote Repository
11. Git Objects
12. Git Workflow
13. Three States of Git
14. Create Your First Repository
15. Create Your First Commit
16. Git Configuration
17. The .git Directory
18. The .gitignore File
19. Git File Tracking
20. HEAD and References
21. Practice Exercises
22. Interview Questions

---

## 1. Introduction to Git

Git is a free tool used by developers to track changes in their code.

It helps developers manage projects, save versions and work together.

### Why do we use Git?

- Track changes in files.
- Restore previous versions.
- Work on different features.
- Collaborate with other developers.
- Maintain project history.

### Check Git version

```bash
git --version
```

Example output:

```text
git version 2.x.x
```

## 2. What is Version Control?

Version Control is a system that tracks changes made to files over time.

For example, imagine you are developing a website.

You make these changes:

```text
Version 1 – Create homepage
Version 2 – Add navigation bar
Version 3 – Add login page
Version 4 – Fix website bugs
```

Version control helps you manage and review these changes.

### Benefits

- Track file changes.
- View previous versions.
- Recover deleted or changed work.
- Work with other developers.

## 3. Types of Version Control

There are three main types.

### 1. Local Version Control

Stores project versions on your own computer.

### 2. Centralized Version Control

Stores project versions on one central server.

Example: SVN.

### 3. Distributed Version Control

Each developer can have a complete copy of the repository and its history.

Example: Git.

## 4. Git vs GitHub

### Git

Git is a tool used to track changes and manage project versions.

### GitHub

GitHub is an online platform used to store Git repositories and collaborate with developers.

| Git                     | GitHub                         |
| ----------------------- | ------------------------------ |
| Version control tool    | Online hosting platform        |
| Works locally           | Accessible online              |
| Tracks changes          | Stores and shares repositories |
| Manages project history | Supports collaboration         |

Other Git hosting platforms include GitLab and Bitbucket.

## 5. Git Architecture

Git mainly works with three areas.

1. Working Directory
2. Staging Area
3. Local Repository

You can also connect your project to a Remote Repository.

### Git workflow diagram

```text
Working Directory
       |
       | git add
       v
Staging Area
       |
       | git commit
       v
Local Repository
       |
       | git push
       v
Remote Repository
```

## 6. Git Repository

A Git Repository is a project folder managed by Git.

It stores project files and their version history.

### Create a repository

```bash
git init
```

### Check repository status

```bash
git status
```

## 7. Working Directory

The Working Directory is the folder where you create and edit your project files.

Example:

```text
MyProject/
│
├── index.html
├── style.css
└── script.js
```

When you change a tracked file, Git detects the modification.

### Check changes

```bash
git status
```

## 8. Staging Area

The Staging Area is where you prepare changes before creating a commit.

### Add one file

```bash
git add index.html
```

### Add all changes

```bash
git add .
```

### Check staged files

```bash
git status
```

## 9. Local Repository

The Local Repository stores your committed changes on your computer.

### Create a commit

```bash
git commit -m "Add homepage"
```

### View commit history

```bash
git log
```

## 10. Remote Repository

A Remote Repository is a copy of your project stored on another computer or online platform such as GitHub.

### View remote connections

```bash
git remote -v
```

### Connect a GitHub repository

```bash
git remote add origin https://github.com/username/repository.git
```

### Push changes to GitHub

```bash
git push -u origin main
```

`origin` is the commonly used name for the remote repository.

## 11. Git Objects

Git stores project information using four main object types.

### 1. Blob

Stores file contents.

### 2. Tree

Stores directory information, including file names and references to other Git objects.

### 3. Commit

Stores information about a project snapshot and its history.

### 4. Tag

An annotated tag stores information about a named Git object, commonly used to mark releases.

Branches and HEAD are references, not Git objects.

## 12. Git Workflow

A common Git workflow has five steps.

1. Create or edit files.
2. Check changes.
3. Stage changes.
4. Create a commit.
5. Push changes to GitHub.

### Example

```bash
git status
git add .
git commit -m "Add login page"
git push
```

## 13. Three States of Git

Git uses three common states to describe tracked file changes.

### 1. Modified

You changed a tracked file, but haven't staged the changes.

### 2. Staged

You selected the changes using `git add`.

### 3. Committed

You saved the staged changes in the local repository using `git commit`.

**Note:** New files that Git doesn't track are called untracked files.

## 14. Create Your First Repository

Follow these steps to create a new Git project.

### Step 1 – Create a folder

```bash
mkdir MyFirstProject
```

### Step 2 – Open the folder

```bash
cd MyFirstProject
```

### Step 3 – Initialize Git

```bash
git init
```

### Step 4 – Check status

```bash
git status
```

Your first Git repository is ready!

## 15. Create Your First Commit

Let's create a file and save it in Git.

### Step 1 – Create a file

```bash
echo "Hello Git" > hello.txt
```

### Step 2 – Check status

```bash
git status
```

### Step 3 – Stage the file

```bash
git add hello.txt
```

### Step 4 – Create a commit

```bash
git commit -m "Initial commit"
```

### Step 5 – View commit history

```bash
git log --oneline
```

Congratulations! You created your first commit.

## 16. Git Configuration

Git Configuration stores information such as your username and email.

### Set username

```bash
git config --global user.name "Your Name"
```

### Set email

```bash
git config --global user.email "your-email@example.com"
```

### View configuration

```bash
git config --list
```

### View username

```bash
git config user.name
```

## 17. The .git Directory

When you run `git init`, Git creates a hidden folder called `.git`.

It stores important Git information, such as:

- Project history
- Git objects
- Branch references
- Repository configuration
- Internal metadata

### View hidden files in PowerShell

```powershell
Get-ChildItem -Force
```

**Important:** Do not delete `.git` unless you intentionally want to remove the repository's Git history and metadata.

## 18. The .gitignore File

`.gitignore` tells Git which untracked files and folders to ignore.

For example, in a Node.js project, we usually ignore `node_modules`.

### Example .gitignore

```gitignore
node_modules/
.env
*.log
dist/
build/
.DS_Store
```

### Meaning

| Pattern         | Purpose                    |
| --------------- | -------------------------- |
| `node_modules/` | Ignore dependencies        |
| `.env`          | Ignore environment files   |
| `*.log`         | Ignore log files           |
| `dist/`         | Ignore distribution folder |
| `build/`        | Ignore build folder        |

**Important:** `.gitignore` does not automatically stop tracking files already tracked by Git.

To stop tracking a file but keep it on your computer:

```bash
git rm --cached filename
```

## 19. Git File Tracking

Git manages files as tracked or untracked.

### Untracked Files

New files that Git has not started tracking.

### Tracked Files

Files that Git already knows about.

Tracked files can be unchanged, modified or staged.

### Start tracking a file

```bash
git add filename
```

### View tracked files

```bash
git ls-files
```

### Check file status

```bash
git status
```

## 20. HEAD and References

### What is HEAD?

HEAD identifies the commit currently checked out. Usually, it points to the current branch.

### What is a Branch?

A branch is a movable reference to a commit.

### View branches

```bash
git branch
```

### Create a branch

```bash
git branch feature-login
```

### Switch to a branch

```bash
git switch feature-login
```

### View latest commit

```bash
git log -1 --oneline
```

### View HEAD reference

```bash
git symbolic-ref HEAD
```

### What is Detached HEAD?

Detached HEAD means you have checked out a specific commit instead of working on a branch.

---

## 21. Practice Exercises

### Beginner Level

1. Install Git.
2. Check the Git version.
3. Create a folder named `GitPractice`.
4. Initialize a repository.
5. Create an `index.html` file.
6. Stage the file.
7. Create your first commit.

### Intermediate Level

1. Configure your Git username and email.
2. Create a `.gitignore` file.
3. Add three files and stage only two.
4. View commit history.
5. Create and switch to a branch.
6. Connect a local repository to GitHub.

### Advanced Level

1. Explore the `.git` directory.
2. Learn about Git objects.
3. Understand HEAD and branch references.
4. Create multiple commits.
5. Push your branch to GitHub.

---

## 22. Interview Questions

**1. What is Git?**

Git is a distributed version control system used to track changes in files.

**2. What is a repository?**

A repository is a project managed by Git.

**3. What is GitHub?**

GitHub is an online platform used to host Git repositories.

**4. What is the staging area?**

It is the place where we prepare changes before committing.

**5. What is a commit?**

A commit saves staged changes in the local repository.

**6. What is a remote repository?**

It is a repository stored outside the local computer, often on GitHub.

**7. What is the .git directory?**

It stores Git metadata, objects and repository history.

**8. What is .gitignore?**

It tells Git which untracked files and folders to ignore.

**9. What is HEAD?**

HEAD identifies the currently checked-out commit.

**10. What is the difference between git add and git commit?**

`git add` stages changes, while `git commit` saves staged changes in the local repository.

---

## Conclusion

Git helps developers track code changes, manage project history and collaborate with others.

Practice Git commands regularly to become comfortable with version control.

### Recommended Learning Path

Git Basics → Git Commands → Branching → Merging → GitHub → Advanced Git.
