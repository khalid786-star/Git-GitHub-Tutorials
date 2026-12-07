**# Git Basics – Complete Tutorial**



**A beginner-to-advanced introduction to Git and its core concepts.**



**## Table of Contents**

**1. Introduction to Git**

**2. Version Control System**

**3. Types of Version Control**

**4. Git vs GitHub**

**5. Git Architecture**

**6. Git Repository**

**7. Working Directory**

**8. Staging Area**

**9. Local Repository**

**10. Remote Repository**

**11. Git Objects**

**12. Git Workflow**

**13. Three States of Git**

**14. Creating Your First Git Repository**

**15. Creating Your First Commit**

**16. Git Configuration**

**17. The .git Directory**

**18. The .gitignore File**

**19. Git File Tracking**

**20. HEAD and References**

**21. Practice Exercises**

**22. Interview Questions**



**---**



**## 1. Introduction to Git**



**Git is a free, open-source, distributed version control system. Developers use it to track changes in source code, manage project history, and collaborate with other developers.**



**### Why use Git?**

**- Track changes made to files.**

**- Restore previous versions of a project.**

**- Work on multiple features using branches.**

**- Collaborate with other developers.**

**- Maintain project history.**



**### Check Git installation**

**```bash**

**git --version**

**```**



**## 2. Version Control System**



**A Version Control System (VCS) is a tool that records changes to files over time.**



**It allows developers to view previous versions, compare changes, and restore earlier work.**



**### Benefits**

**- Change tracking**

**- Version history**

**- Collaboration**

**- Backup and recovery**

**- Branch management**



**## 3. Types of Version Control**



**There are three major types of version control systems.**



**### Local Version Control**

**Stores version history on the developer's local computer.**



**### Centralized Version Control**

**Stores project history on a central server. Developers connect to that server to access the project.**



**Example: SVN.**



**### Distributed Version Control**

**Every developer can have a complete copy of the repository and its history.**



**Example: Git.**



**## 4. Git vs GitHub**



**### Git**

**Git is a version control system that tracks changes in files and manages project history.**



**### GitHub**

**GitHub is an online platform that hosts Git repositories and supports collaboration.**



**| Git | GitHub |**

**|---|---|**

**| Version control system | Repository hosting platform |**

**| Works locally | Works online |**

**| Tracks file changes | Hosts and shares repositories |**

**| Developed by the Git project | Owned by Microsoft |**



**Other Git hosting platforms include GitLab and Bitbucket.**



**## 5. Git Architecture**



**Git manages project changes using three main areas:**

**1. Working Directory**

**2. Staging Area**

**3. Local Repository**



**A remote repository can also be used to share changes with other developers.**



**```text**

**Working Directory**

&#x20;      **|**

&#x20;      **| git add**

&#x20;      **v**

**Staging Area**

&#x20;      **|**

&#x20;      **| git commit**

&#x20;      **v**

**Local Repository**

&#x20;      **|**

&#x20;      **| git push**

&#x20;      **v**

**Remote Repository**

**```**



**## 6. Git Repository**



**A Git repository is a project directory whose history and changes are managed by Git.**



**A repository contains project files and Git metadata.**



**Create a repository:**

**```bash**

**git init**

**```**



**Check repository status:**

**```bash**

**git status**

**```**



**## 7. Working Directory**



**The working directory is the folder where you create, edit, and delete project files.**



**Example:**

**```text**

**MyProject/**

&#x20;   **index.html**

&#x20;   **style.css**

&#x20;   **script.js**

**```**



**When you modify a tracked file, Git detects that it has changed.**



**Check changes:**

**```bash**

**git status**

**```**



**## 8. Staging Area**



**The staging area is the intermediate area where you select changes for the next commit.**



**Add one file:**

**```bash**

**git add index.html**

**```**



**Add all changes in the current directory:**

**```bash**

**git add .**

**```**



**Check staged changes:**

**```bash**

**git status**

**```**



**## 9. Local Repository**



**The local repository stores committed project snapshots and their history on your computer.**



**Create a commit:**

**```bash**

**git commit -m "Add homepage"**

**```**



**View commit history:**

**```bash**

**git log**

**```**



**## 10. Remote Repository**



**A remote repository is a version of your repository hosted on another computer or online platform such as GitHub.**



**View remote connections:**

**```bash**

**git remote -v**

**```**



**Add a remote:**

**```bash**

**git remote add origin https://github.com/username/repository.git**

**```**



**Push your branch:**

**```bash**

**git push -u origin main**

**```**



**The name `origin` is a commonly used default name for a remote connection.**



**## 11. Git Objects**



**Git stores repository data using four main object types.**



**### Blob**

**Stores the contents of a file.**



**### Tree**

**Stores directory information, including file names and references to blobs or other trees.**



**### Commit**

**Stores information about a project snapshot, its parent commit, author, message, and related tree.**



**### Annotated Tag**

**Stores a named reference to a particular Git object, along with tag metadata.**



**Git also uses references such as branches and HEAD to identify commits. References are not objects.**



**## 12. Git Workflow**



**A common Git workflow is:**

**1. Create or modify project files.**

**2. Check changes using `git status`.**

**3. Stage selected changes using `git add`.**

**4. Create a commit using `git commit`.**

**5. Push commits to GitHub using `git push`.**



**Example:**

**```bash**

**git status**

**git add .**

**git commit -m "Add login page"**

**git push**

**```**



**## 13. Three States of Git**



**Git commonly describes file changes using three states.**



**### Modified**

**A tracked file has been changed but the changes have not been staged.**



**### Staged**

**Changes have been selected for the next commit using `git add`.**



**### Committed**

**Changes have been saved in the local repository through a commit.**



**An untracked file is a new file Git has not started tracking yet.**



**## 14. Creating Your First Git Repository**



**Create a project folder:**

**```bash**

**mkdir MyFirstProject**

**```**



**Enter the folder:**

**```bash**

**cd MyFirstProject**

**```**



**Initialize Git:**

**```bash**

**git init**

**```**



**Check status:**

**```bash**

**git status**

**```**



**Git has now initialized a repository inside your project.**



**## 15. Creating Your First Commit**



**Create a file:**

**```bash**

**echo "Hello Git" > hello.txt**

**```**



**Check status:**

**```bash**

**git status**

**```**



**Stage the file:**

**```bash**

**git add hello.txt**

**```**



**Create the first commit:**

**```bash**

**git commit -m "Initial commit"**

**```**



**View the commit:**

**```bash**

**git log --oneline**

**```**



**## 16. Git Configuration**



**Git configuration controls settings such as your username and email address.**



**Set your global username:**

**```bash**

**git config --global user.name "Your Name"**

**```**



**Set your global email:**

**```bash**

**git config --global user.email "your-email@example.com"**

**```**



**View configuration:**

**```bash**

**git config --list**

**```**



**Show where configuration values are stored:**

**```bash**

**git config --list --show-origin**

**```**



**View a specific setting:**

**```bash**

**git config user.name**

**```**



**## 17. The .git Directory**



**When you run `git init`, Git creates a hidden `.git` directory.**



**It stores important repository information, including:**

**- Object database**

**- References**

**- Configuration**

**- Repository metadata**

**- Logs and other internal information**



**List hidden files on Linux or macOS:**

**```bash**

**ls -la**

**```**



**List hidden items in PowerShell:**

**```powershell**

**Get-ChildItem -Force**

**```**



**Do not delete the `.git` directory unless you intentionally want to remove the repository's Git metadata.**



**## 18. The .gitignore File**



**The `.gitignore` file tells Git which untracked files and directories to ignore.**



**Create a file named `.gitignore` in your project root.**



**Example:**

**```gitignore**

**node\_modules/**

**.env**

**\*.log**

**dist/**

**build/**

**.DS\_Store**

**```**



**Meaning:**

**- `node\_modules/` ignores the Node.js dependency folder.**

**- `.env` ignores environment configuration files.**

**- `\*.log` ignores files ending in `.log`.**

**- `dist/` ignores the distribution folder.**



**Important: `.gitignore` does not automatically stop tracking files that Git already tracks.**



**To stop tracking a file while keeping it locally:**

**```bash**

**git rm --cached filename**

**```**



**## 19. Git File Tracking**



**Git tracks files through different stages.**



**### Untracked**

**A new file that Git has not started tracking.**



**### Tracked**

**A file Git already knows about. It can be unchanged, modified, or staged.**



**Start tracking a new file:**

**```bash**

**git add filename**

**```**



**Check tracked files:**

**```bash**

**git ls-files**

**```**



**Check the status of all files:**

**```bash**

**git status**

**```**



**## 20. HEAD and References**



**### HEAD**

**HEAD identifies the currently checked-out commit. Usually, it points symbolically to the current branch.**



**### Branch**

**A branch is a movable reference to a commit.**



**Example:**

**```bash**

**git branch**

**```**



**Create a branch:**

**```bash**

**git branch feature-login**

**```**



**Switch branches:**

**```bash**

**git switch feature-login**

**```**



**View the current commit:**

**```bash**

**git log -1 --oneline**

**```**



**View HEAD information:**

**```bash**

**git symbolic-ref HEAD**

**```**



**A detached HEAD state occurs when you check out a commit directly instead of working on a branch.**



**---**



**## 21. Practice Exercises**



**### Beginner Level**

**1. Install Git and check its version.**

**2. Create a folder named `GitPractice`.**

**3. Initialize it using `git init`.**

**4. Create a file named `index.html`.**

**5. Check the repository status.**

**6. Stage the file using `git add`.**

**7. Create your first commit.**



**### Intermediate Level**

**1. Configure your Git username and email.**

**2. Create a `.gitignore` file.**

**3. Add three files and stage only two.**

**4. View commit history.**

**5. Create a branch and switch to it.**

**6. Connect a local repository to GitHub.**



**### Advanced Level**

**1. Explore the `.git` directory.**

**2. Inspect Git objects using Git commands.**

**3. Understand the difference between HEAD and a branch reference.**

**4. Create multiple commits and inspect their history.**

**5. Push your local branch to a remote repository.**



**---**



**## 22. Interview Questions**



**### 1. What is Git?**

**Git is a free, open-source, distributed version control system.**



**### 2. What is a repository?**

**A repository is a project whose files and history are managed by Git.**



**### 3. What is the difference between Git and GitHub?**

**Git manages version history. GitHub hosts Git repositories online and provides collaboration features.**



**### 4. What is the staging area?**

**It is the intermediate area where changes are selected before committing.**



**### 5. What is a commit?**

**A commit records a snapshot of staged changes in the local repository.**



**### 6. What is a remote repository?**

**A repository hosted outside your local working environment, often on GitHub.**



**### 7. What is .git?**

**It is the hidden directory containing Git repository metadata and internal data.**



**### 8. What is .gitignore?**

**It specifies untracked files and directories that Git should ignore.**



**### 9. What is HEAD?**

**HEAD identifies the currently checked-out commit, usually through the current branch.**



**### 10. What is the difference between git add and git commit?**

**`git add` stages changes. `git commit` records staged changes in the local repository.**



**---**



**## Conclusion**



**Git is an essential tool for modern software development. Learn its fundamentals, practice commands regularly, and use GitHub to maintain and share your programming projects.**



**Recommended learning order: Git Basics → Git Commands → Branching → Merging → GitHub → Advanced Git.**

