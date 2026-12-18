# Lesson 7. Git Basics: Version Control System, Git Commands, Repository Management

**Estimated Time:** \~23m

## Summary

Git has revolutionized the way developers manage code and collaborate on projects. As the most widely used version control system in the world, Git enables teams to work together seamlessly while maintaining a complete history of every change made to a project. This comprehensive guide covers the fundamental concepts of Git, from understanding version control systems to setting up your first repository and following best practices for effective collaboration.

## Plan

* Introduction

* Version Control Basics - What is VCS, Git fundamentals, three states

* GitHub Platform - Features, local vs remote repositories

* Git Workflow - Repository initialization, cloning, basic commands

* Best Practices - Configuration, commit messages, .gitignore

* Everyday Git Cheat Sheet

* How to Fix Common Situations

* Common Beginner Mistakes

* Summary

* Practical Exercises

* Self-check Quiz

## Introduction

Git has revolutionized the way developers manage code and collaborate on projects. As the most widely used version control system in the world, Git enables teams to work together seamlessly while maintaining a complete history of every change made to a project. This comprehensive guide covers the fundamental concepts of Git, from understanding version control systems to setting up your first repository and following best practices for effective collaboration.

> **In simple words:** Git is a "save game" system for your project. Each **commit** is a save point with a short note about what you did, and you can always return to any save point. A **branch** is a parallel storyline where you can experiment without breaking the main one. **GitHub** is a shelf in the cloud where you keep a copy of all your saves and share them with your team.

### Version Control Basics - What is VCS, Git fundamentals, three states

#### What is Version Control System (VCS)?

A VCS is a tool that tracks changes to files over time, providing a complete history of modifications and enabling collaboration between multiple developers. Imagine having a time machine for your code - that's essentially what a Version Control System provides by keeping track of every change you make and allowing you to go back to any previous version whenever needed.

**Key Benefits:**

* **History tracking** allows you to see what changed and when, providing complete visibility into your project's evolution

* **Collaboration** enables multiple people to work on the same project simultaneously and combine (merge) their work; if two people change the same lines, Git asks you to resolve a *conflict*

* **Backup** once you push your repository to a remote server (e.g. GitHub), a full copy of the history is stored there too (a repository that exists only on your laptop is *not* a backup)

* **Branching** allows you to work on features independently without affecting the main codebase

Version control systems are essential for any serious software development project, whether you're working alone or as part of a team. They provide safety, organization, and enable complex workflows that would be impossible to manage manually.

#### VCS Types Comparison

There are three main types of version control systems, each with different approaches to managing file changes and collaboration.

**Local VCS** like RCS (Revision Control System) keeps a simple database of file changes on a single machine, providing basic version history but no collaboration capabilities.

**Centralized VCS** like SVN (Subversion) uses a single server repository that all developers connect to, enabling collaboration but creating a single point of failure and requiring a network connection for most operations (committing, viewing history).

**Distributed VCS** like Git provides multiple copies with full history, allowing developers to work offline and providing redundancy while enabling complex collaboration workflows.

Each type has its advantages and disadvantages, but distributed systems like Git have become the industry standard due to their flexibility, performance, and robust collaboration features.

#### What is Git?

Git is a distributed version control system that revolutionized version control by making every developer's copy a complete **repository** (a "repo": a project folder whose whole history Git tracks; the history lives in a hidden `.git` folder inside it). Unlike centralized systems, Git doesn't rely on a single server - every clone contains the entire project history, enabling powerful workflows and offline development.

**Key Characteristics:**

* **Distributed architecture** means every copy has complete history, allowing developers to work independently and merge changes later

* **Local repository** provides a full database on your computer, enabling fast operations and offline work

* **Snapshot-based storage** stores complete file states rather than just changes, making operations fast and reliable

* **Integrity** every commit and file is identified by a hash (a fingerprint calculated from its content, SHA-1 by default; newer Git versions also support SHA-256), so any corruption or tampering is detected. The short hash like `4e4bb00` that you see in `git log` is the commit's ID

Git was created by Linus Torvalds in 2005 to manage the Linux kernel development and has since become the de facto standard for version control in software development.

#### Git's Three States

Git has three main states for your files, creating a clear workflow for managing changes and ensuring data integrity.

**Working Directory** contains your current files as you see them in your file system, where you make changes and modifications to your code.

**Staging Area** (also called the index) contains files that are ready to be committed, allowing you to review and organize changes before making them permanent.

**Repository** stores committed changes permanently, creating a complete history of your project that can be accessed and referenced at any time. Each **commit** is a saved snapshot of the staged files plus a message, the author and the date.

The everyday cycle is: edit files (working directory) → `git add` (staging area) → `git commit` (repository).

Understanding these three states is crucial for effective Git usage, as they define the workflow for tracking changes and creating project history.

#### Git's Snapshot Approach

Git stores complete snapshots rather than just changes, which provides several advantages over delta-based systems.

**Snapshot storage** means Git stores complete file states at each commit, making it easy to understand what the project looked like at any point in time.

**Efficiency** is maintained by only storing changed files in each snapshot, while unchanged files are referenced from previous commits.

**History preservation** ensures that complete project history is maintained, allowing you to see exactly what changed between any two commits.

**Speed** is achieved because almost all operations work with the local repository without network access, and creating a branch only creates a tiny pointer to a commit.

This snapshot-based approach makes Git particularly powerful for branching and merging operations, as it can quickly switch between different states of your project.

### GitHub Platform - Features, local vs remote repositories

#### What is GitHub?

GitHub is a web-based platform for Git repositories that provides hosting, collaboration tools, and project management features. It has become the largest code hosting platform in the world, with millions of developers using it for open source and private projects.

**Key Features:**

* **Hosting** provides cloud storage for Git repositories, making them accessible from anywhere

* **Collaboration** offers pull requests, issues, and wikis for team-based development

* **Open Source** hosts millions of public projects that developers can contribute to and learn from

* **Additional Features** include Actions for CI/CD, Pages for hosting websites, and Desktop app for easier Git management

GitHub has become essential for modern software development, providing not just repository hosting but a complete ecosystem for project management and collaboration.

#### GitHub Features Overview

GitHub provides powerful collaboration tools that extend far beyond simple repository hosting, enabling teams to work together effectively on complex projects.

**Pull Requests** enable code review and collaboration by allowing developers to propose changes and discuss them before merging.

**Issues** provide bug tracking and feature request management, helping teams organize and prioritize work.

**Wikis** offer project documentation capabilities, allowing teams to maintain comprehensive project information.

**Actions** provide CI/CD automation, enabling automated testing, building, and deployment of projects.

These features make GitHub much more than just a code repository - it's a complete project management and collaboration platform.

#### Local vs Remote Repositories

Understanding the relationship between local and remote repositories is crucial for effective Git usage and collaboration.

**Local Repository** is a Git database stored on your computer that contains the complete project history and allows you to work offline.

**Remote Repository** is a Git database stored on a server (like GitHub) that serves as a central location for collaboration and backup.

**Synchronization** keeps local and remote repositories in sync by pushing local changes to remote and pulling remote changes to local.

**Cloning** creates a local copy from a remote repository, downloading the complete project history and setting up the connection.

This distributed approach allows developers to work independently while maintaining the ability to collaborate and share changes when needed.

#### Repository Cloning

Cloning a remote repository creates a local copy with the complete project history and establishes a connection to the remote repository.

**Basic cloning** downloads the entire repository with its full history; the default branch (usually `main`) is checked out, and the other branches are available as `origin/<branch-name>`.

**Directory specification** allows you to clone into a specific directory name rather than using the repository name.

**Branch cloning** with `-b` still downloads everything but starts you on the given branch. To download less, add `--single-branch` (only that branch) or `--depth 1` (only the latest commit).

```bash
# Clone a repository
git clone https://github.com/username/repository.git

# Clone to specific directory
git clone https://github.com/username/repository.git my-project

# Clone and start on a specific branch (all branches are still downloaded)
git clone -b branch-name https://github.com/username/repository.git

# Download only one branch / only the latest commit (faster for big projects)
git clone -b branch-name --single-branch https://github.com/username/repository.git
git clone --depth 1 https://github.com/username/repository.git

```

Cloning is typically the first step when starting work on an existing project or when you want to contribute to an open source project.

### Git Workflow - Repository initialization, cloning, basic commands

#### Repository Initialization - git init

Initializing a new Git repository creates the necessary structure to start tracking changes in your project.

> **Warning:** Before your very first commit, configure Git once per computer (see **Git Configuration** below). Without `user.name` and `user.email`, `git commit` fails with *"Author identity unknown"*. Without `init.defaultBranch main`, `git init` still names the first branch `master` (you can rename it later with `git branch -M main`).

**Basic initialization** creates a new Git repository in the current directory, setting up the necessary files and folders.

**Directory specification** creates a new folder and initializes a repository inside it (`git init my-new-project`), useful for organizing multiple projects. Always make sure you are in your project folder: running `git init` in your home folder would make Git track everything there.

**Status checking** helps you verify that the repository was created successfully and see the current state of your files.

```bash
# Initialize new repository
git init

# Initialize in specific directory
git init my-new-project

# Check repository status
git status

```

Repository initialization is the first step when starting a new project and enables all Git functionality for that directory.

#### Repository Structure

Understanding the .git directory structure helps you understand how Git stores and manages your project data.

**.git directory** contains all Git data and metadata for your repository, including the complete project history.

**config file** stores repository-specific configuration settings that override global Git settings.

**objects directory** contains the Git object database where all your files, commits, and other data are stored.

**refs directory** contains references to commits and branches, making it easy to navigate your project history.

**HEAD file** points to the branch (or commit) you currently have checked out.

Never edit the `.git` folder by hand. Deleting it deletes the whole history of the project (your current files stay, but Git forgets everything).

This structure is what makes Git so powerful - it's a complete database of your project's history stored locally on your machine.

#### Git Configuration

Configuring Git with your identity and preferences ensures that your commits are properly attributed and that Git behaves according to your preferences.

**User identity** sets your name and email address, which will be associated with all commits you make. Use the same email as your GitHub account, so that GitHub links the commits to your profile.

**Default branch** specifies which branch is created when initializing new repositories.

**Configuration checking** allows you to view all current Git settings to ensure they're correct.

```bash
# Set user identity
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Set default branch
git config --global init.defaultBranch main

# Optional: open VS Code (instead of Vim) when Git asks for a commit message
git config --global core.editor "code --wait"

# Check configuration
git config --list
git config user.name   # show one value

```

Proper Git configuration is essential for professional development and ensures that your commits are properly attributed.

#### Basic Git Workflow

The essential Git workflow for beginners involves four main steps that form the foundation of version control.

**Check status** using `git status` to see what files have changed and what's ready to be committed.

**Add files** using `git add` to stage changes for commit, allowing you to select which changes to include.

**Commit changes** using `git commit` to create a snapshot of your staged changes with a descriptive message.

**View history** using `git log` to see the commit history and understand how your project has evolved.

```bash
# Check status
git status

# Add files to staging
git add filename.txt
git add .  # Stage all changes in the current folder and its subfolders

# See exactly what changed (before staging)
git diff

# Commit changes
git commit -m "Initial commit"

# View history
git log

```

This workflow forms the foundation of Git usage and should be practiced regularly to become comfortable with version control.

### Best Practices - Configuration, commit messages, .gitignore

#### Repository Best Practices

Following best practices for Git usage ensures clean project history, effective collaboration, and professional development standards.

**Meaningful commits** with clear commit messages help team members understand what changed and why, making project history more valuable. Common conventions: a short first line (about 50 characters), imperative mood ("Add login form", not "Added login form"), and in many teams the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) prefixes `feat:`, `fix:`, `docs:`, `refactor:`, `test:`.

**Regular commits** made often and early create a detailed history and reduce the risk of losing work.

**Branch naming** using descriptive names helps organize work and makes it easier to understand what each branch contains.

**Gitignore files** (a file named `.gitignore` in the project root) exclude unnecessary files from version control, keeping the repository clean and focused on source code: dependencies (`node_modules/`), build output (`dist/`), logs and secret files (`.env`). `.gitignore` only affects files that are not tracked yet; a file that is already committed must be removed from Git with `git rm --cached` (see "How to Fix Common Situations" below).

```bash
# Good commit messages
git commit -m "Add user authentication feature"
git commit -m "feat: add login form"        # Conventional Commits style
git commit -m "fix: handle empty email field"

# Bad commit message
git commit -m "fix"

# Create .gitignore from the terminal
echo "node_modules/" >> .gitignore
echo "*.log" >> .gitignore
```

A typical `.gitignore` for a Node.js project:

```bash
# Comments start with # at the BEGINNING of a line
# Dependencies (reinstalled with npm install)
node_modules/
# Build output
dist/
# Logs
*.log
# Secrets - never commit them
.env

# WRONG: a comment at the end of a line is treated as part of the pattern,
# so the next line does NOT ignore .log files:
# *.log  # logs

```

These practices are essential for professional development and make your projects more maintainable and collaborative.

#### Common Git Scenarios

Understanding common Git scenarios helps you apply version control effectively in different development situations.

**Starting new project** involves initializing a repository, making initial commits, and optionally connecting to a remote repository.

**Contributing to project** requires cloning an existing repository, making changes, and pushing them back to the remote.

**Personal projects** can use local repositories only, providing version control without the need for remote hosting.

**Team projects** require both local and remote repositories with regular synchronization to enable collaboration.

Each scenario has its own workflow and considerations, but they all follow the same fundamental Git principles.

#### Git vs Other VCS

Git has become the most popular version control system for several compelling reasons that make it superior to alternatives.

**Distributed architecture** allows work offline with full history, eliminating the single point of failure present in centralized systems.

**Performance** provides fast operations and branching, making it suitable for large projects with many contributors.

**Flexibility** supports multiple workflows and can adapt to different team structures and development processes.

**Industry standard**: more than 90% of developers use Git (Stack Overflow Developer Survey), which means better tooling, documentation, and community support.

These advantages have made Git the clear choice for modern software development, from small personal projects to large enterprise applications.

#### Next Steps and Resources

After mastering the basics, there are several areas to explore for continued Git learning and improvement.

**More Git commands** (`git remote`, `git push`, `git pull`, branches and merge conflicts) are covered in Lesson №8.

**GitHub account** creation and first repository setup enable collaboration and project sharing.

**Practice** using Git in real projects helps reinforce learning and develop muscle memory for common operations.

**Resources** including the free official book [Pro Git](https://git-scm.com/book/en/v2) and the interactive game [Learn Git Branching](https://learngitbranching.js.org/) provide ongoing learning opportunities.

Continuous learning and practice are essential for mastering Git and becoming an effective developer.

### Everyday Git Cheat Sheet

| Command | What it does |
| --- | --- |
| `git init` | Start tracking the current folder (creates `.git`) |
| `git clone <url>` | Download a remote repository with its full history |
| `git status` | Show changed, staged and untracked files (run it often!) |
| `git diff` / `git diff --staged` | Show unstaged / staged changes line by line |
| `git add <file>` / `git add .` | Stage changes for the next commit |
| `git commit -m "message"` | Save the staged changes as a new commit |
| `git log --oneline` | Show the commit history, one line per commit |
| `git branch` | List branches (`*` marks the current one) |
| `git switch <branch>` / `git switch -c <new>` | Switch to a branch / create a branch and switch to it |
| `git merge <branch>` | Merge another branch into the current one |
| `git push` / `git pull` | Send your commits to / get new commits from the remote |

### How to Fix Common Situations

* **Forgot to add a file to the last commit** (not pushed yet):

```bash
git add forgotten-file.js
git commit --amend --no-edit   # adds the file to the last commit, keeps its message
```

* **Typo in the last commit message** (not pushed yet): `git commit --amend -m "Correct message"`

* **Staged a file by mistake:** `git restore --staged file.js` (your changes stay in the file, they are only unstaged)

* **Want to throw away uncommitted changes in a file:** `git restore file.js` (careful: these changes are lost for good)

* **Committed `node_modules/` or `.env` by accident:** add it to `.gitignore`, then run `git rm -r --cached node_modules` (the files stay on disk, Git stops tracking them) and commit. If a password or key was pushed, treat it as leaked and change it.

* **Committed to the wrong branch** (not pushed yet): `git branch right-branch` (a new branch keeps your commit), then `git reset --hard HEAD~1` (removes the commit from the current branch; run it only when `git status` is clean), then `git switch right-branch`. More options in Lesson №8.

* **Merge conflict:** Git marks the conflicting part of the file. Between `<<<<<<< HEAD` and `=======` is your version, between `=======` and `>>>>>>> branch-name` is the incoming one. Keep the code you need, delete the three marker lines, then `git add <file>` and `git commit`. `git merge --abort` cancels the merge. More in Lesson №8.

`--amend` replaces the last commit with a new one (new hash). Do not amend commits that you have already pushed and others may have pulled.

### Common Beginner Mistakes

* **Committing before configuring Git:** set `user.name` and `user.email` first, otherwise you get *"Author identity unknown"*.

* **Expecting `main` after `git init`:** without `git config --global init.defaultBranch main` the first branch is called `master`.

* **Forgetting `git add`:** `git commit` saves only *staged* changes. Check with `git status` before every commit.

* **Committing `node_modules/`, build output or `.env`:** create `.gitignore` before the first commit.

* **Running `git init` in the wrong folder:** always `cd` into the project folder first and check where you are with `pwd`.

* **Getting stuck in Vim after `git commit` without `-m`:** type your message, press `Esc`, type `:wq` and press Enter (or set `core.editor` as shown above).

### Summary

Git basics form the foundation of modern software development and collaboration, providing essential tools for managing code changes and working with teams.

**Key Concepts:**

* **VCS** provides version control, history tracking, and collaboration capabilities essential for professional development

* **Git** offers distributed, snapshot-based version control with local repositories and complete history

* **GitHub** provides web-based platform with collaboration features, hosting, and project management tools

* **Workflow** involves clone, init, add, commit, push, and pull operations for effective version control

* **Best practices** including meaningful commits, .gitignore files, and regular commits ensure clean project history

**Key Takeaways:**

* **Master basic Git commands** to build a solid foundation for all future development work

* **Understand repository concepts** including local vs remote repositories and their relationships

* **Follow best practices** for commit messages, file organization, and collaboration

* **Practice regularly** with real projects to develop confidence and muscle memory

* **Explore advanced features** as you become comfortable with the basics

### Practical Exercises

#### Exercise 1: Initialize Your First Git Repository

Create and set up your first Git repository.

**Task:**

Initialize a new Git repository, create some files, and make your first commit.

**Before you start (once per computer):**

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --global init.defaultBranch main
```

**Steps:**

1. Create a new folder for your project

2. Initialize a Git repository

3. Create a simple file (like `hello.txt`)

4. Add the file to staging

5. Make your first commit

**Commands to run:**

```bash
mkdir my-first-project
cd my-first-project
git init
echo "Hello, Git!" > hello.txt
git add hello.txt
git commit -m "Add hello.txt file"
git status

```

**Expected Output:**

```plaintext
Initialized empty Git repository in /path/to/my-first-project/.git/
[main (root-commit) 4e4bb00] Add hello.txt file
 1 file changed, 1 insertion(+)
 create mode 100644 hello.txt
On branch main
nothing to commit, working tree clean

```

Your commit hash (`4e4bb00`) will be different, because it depends on the content, author and time. If you see `master` instead of `main`, you skipped `init.defaultBranch`; rename the branch with `git branch -M main`.

* **Solution**

```bash
# Step 1: Create project directory
mkdir my-first-project
cd my-first-project

# Step 2: Initialize Git repository
git init

# Step 3: Create a file
echo "Hello, Git!" > hello.txt

# Step 4: Check status
git status

# Step 5: Add file to staging
git add hello.txt

# Step 6: Make first commit
git commit -m "Add hello.txt file"

# Step 7: Check final status
git status

```

* **What you should see:**

  * Repository initialized successfully

  * File created and staged

  * First commit made

  * Working tree clean

#### Exercise 2: Track Multiple Files and Make Commits

Practice adding multiple files and making several commits.

**Task:**

Create multiple files, modify them, and make separate commits for each change. Continue in the same `my-first-project` folder from Exercise 1.

**Steps:**

1. Create three files: `index.html`, `style.css`, `script.js`

2. Add and commit each file separately

3. Modify one file and commit the change

4. Check the commit history

**Commands to run:**

```bash
echo "My Website" > index.html
git add index.html
git commit -m "Add HTML file"

echo "body { color: blue; }" > style.css
git add style.css
git commit -m "Add CSS file"

echo "console.log('Hello World');" > script.js
git add script.js
git commit -m "Add JavaScript file"

echo "My Awesome Website" > index.html
git add index.html
git commit -m "Update HTML title"

git log --oneline

```

**Expected Output:**

```plaintext
[main f8425c8] Add HTML file
 1 file changed, 1 insertion(+)
 create mode 100644 index.html
[main 7683cb8] Add CSS file
 ...
[main 1f77023] Add JavaScript file
 ...
[main eb98646] Update HTML title
 1 file changed, 1 insertion(+), 1 deletion(-)

# git log --oneline (newest commit first):
eb98646 (HEAD -> main) Update HTML title
1f77023 Add JavaScript file
7683cb8 Add CSS file
f8425c8 Add HTML file
4e4bb00 Add hello.txt file

```

* **Solution**

```bash
# Create and commit HTML file
echo "My Website" > index.html
git add index.html
git commit -m "Add HTML file"

# Create and commit CSS file
echo "body { color: blue; }" > style.css
git add style.css
git commit -m "Add CSS file"

# Create and commit JavaScript file
echo "console.log('Hello World');" > script.js
git add script.js
git commit -m "Add JavaScript file"

# Modify HTML file and commit change
echo "My Awesome Website" > index.html
git add index.html
git commit -m "Update HTML title"

# View commit history
git log --oneline

```

* **What you should see:**

  * Four new commits (plus the one from Exercise 1), newest on top

  * Each file added individually

  * One file modified and committed

  * Clean commit history

#### Exercise 3: Work with Git Status and File States

Practice checking file status and understanding different file states.

**Task:**

Create files in different states and use `git status` to see how Git tracks them.

**Steps:**

1. Create a new file (untracked)

2. Add it to staging (staged)

3. Commit it (committed)

4. Modify it (modified)

5. Check status at each step

6. Commit the change, so that the next exercise starts with a clean working tree

**Commands to run:**

```bash
echo "This is a new file" > newfile.txt
git status

git add newfile.txt
git status

git commit -m "Add newfile.txt"
git status

echo "This file has been modified" > newfile.txt
git status

git add newfile.txt
git status

git commit -m "Update newfile.txt"

```

**Expected Output:**

```plaintext
# After creating file
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        newfile.txt

# After adding to staging
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   newfile.txt

# After committing
nothing to commit, working tree clean

# After modifying
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   newfile.txt

# After staging the modified file
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   newfile.txt

```

* **Solution**

```bash
# Step 1: Create untracked file
echo "This is a new file" > newfile.txt
git status

# Step 2: Add to staging
git add newfile.txt
git status

# Step 3: Commit the file
git commit -m "Add newfile.txt"
git status

# Step 4: Modify the file
echo "This file has been modified" > newfile.txt
git status

# Step 5: Stage the modified file
git add newfile.txt
git status

# Step 6: Commit the change
git commit -m "Update newfile.txt"

```

* **What you should see:**

  * File goes from untracked → staged → committed → modified → staged → committed

  * Different status messages for each state

  * Git clearly shows what needs to be done

#### Exercise 4: Create and Switch Between Branches

Practice working with branches in Git.

**Task:**

Create a new branch, make changes, and switch between branches. `git checkout <branch>` is the classic command; modern Git also has `git switch <branch>` (and `git switch -c <new-branch>` to create and switch in one step), which does the same thing and is easier to remember.

**Steps:**

1. Create a new branch called `feature`

2. Switch to the new branch

3. Make some changes

4. Switch back to main

5. List all branches

**Commands to run:**

```bash
git branch feature
git checkout feature
echo "This is a new feature" > feature.txt
git add feature.txt
git commit -m "Add new feature"

git checkout main
git branch
git log --oneline

```

**Expected Output:**

```plaintext
Switched to branch 'feature'
[feature bc654be] Add new feature
 1 file changed, 1 insertion(+)
 create mode 100644 feature.txt
Switched to branch 'main'
  feature
* main
7bd34db (HEAD -> main) Update newfile.txt
754d451 Add newfile.txt
...

```

Note: the "Add new feature" commit is not in the `main` log, and `ls` on `main` does not show `feature.txt`. The file exists only on the `feature` branch until you merge it (Exercise 5).

* **Solution**

```bash
# Step 1: Create a new branch (you stay on main)
git branch feature

# Step 2: Switch to it (modern alternative: git switch feature)
git checkout feature

# Step 3: Make and commit a change on the feature branch
echo "This is a new feature" > feature.txt
git add feature.txt
git commit -m "Add new feature"

# Step 4: Switch back to main (or: git switch main)
git checkout main

# Step 5: List branches; * marks the current one
git branch
git log --oneline
```

* **What you should see:**

  * Two branches: `feature` and `main` (current)

  * `feature.txt` exists only on the `feature` branch

#### Exercise 5: Merge Branches

Practice merging changes from one branch into another.

**Task:**

Merge the feature branch into the main branch.

**Steps:**

1. Switch to main branch

2. Merge the feature branch

3. Check the result

4. Delete the feature branch

**Commands to run:**

```bash
git checkout main
git merge feature
git log --oneline
git branch -d feature
git branch

```

**Expected Output:**

```plaintext
Already on 'main'
Updating 7bd34db..bc654be
Fast-forward
 feature.txt | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 feature.txt
bc654be (HEAD -> main, feature) Add new feature
7bd34db Update newfile.txt
...
Deleted branch feature (was bc654be).
* main

```

**Fast-forward** means `main` had no new commits of its own since `feature` was created, so Git simply moved the `main` pointer forward to the feature commit; no merge commit was needed.

* **Solution**

```bash
# Switch to main branch
git checkout main

# Merge feature branch
git merge feature

# Check the result
git log --oneline

# Delete the feature branch
git branch -d feature

# List remaining branches
git branch

```

* **What you should see:**

  * Feature branch successfully merged

  * Feature file now exists in main branch

  * Feature branch deleted

  * Only main branch remains

### Self-check Quiz

Check yourself with the quiz that follows this lesson in the LMS. You can take it as many times as you like — use it as a trainer: after each attempt, look at the correct answers for the questions you got wrong and go back to the matching section of the lesson.

## Quiz 7: Git Basics

**Estimated Time:** \~7m

### 1. You created branch feature from main, made two commits on feature, and made no new commits on main. Then on main you run git merge feature. What does Git do?

* ( ) It deletes the feature branch automatically

* ( ) A fast-forward: it moves the main pointer to the latest feature commit without creating a merge commit

* ( ) It copies the files but leaves main pointing at the old commit

* ( ) It creates a merge commit and reports a conflict

### 2. A .env file with secrets was committed last week. Today you add the line .env to .gitignore and commit. What happens to .env?

* ( ) Git keeps tracking it; you must also run git rm --cached .env and commit

* ( ) The commit is rejected until the file is renamed

* ( ) Git automatically stops tracking it and removes it from history

* ( ) Git deletes the file from your disk

### 3. You edited the tracked file app.js and created a new file notes.txt. Then you run:

```bash
git add app.js
git commit -m "Fix login check"
```

### What is the result?

* ( ) The commit fails because notes.txt is not staged

* ( ) Nothing is committed until you run git push

* ( ) The commit contains only the app.js change; notes.txt stays untracked

* ( ) The commit contains both app.js and notes.txt

### 4. Which of these usually belong in the .gitignore of a Node.js project?

* \[ \] package.json

* \[ \] dist/

* \[ \] node_modules/

* \[ \] src/index.js

* \[ \] .env

### 5. The company server hosting your team's remote repository is down for a day. Since you use Git, what can you still do on your laptop?

* ( ) Only run git push, which queues changes for later

* ( ) Only read files; commits need a connection to the server

* ( ) Create commits and browse the full project history locally

* ( ) Nothing, every Git operation needs the server

### 6. You changed index.html but have not run any Git command yet. Which statement describes its state?

* ( ) It is modified in the working directory and not yet in the staging area

* ( ) It is pushed to the remote repository

* ( ) It is saved in the repository as a new commit

* ( ) It is already staged, because Git watches the file automatically

### 7. You forgot to include a file in your last commit, which you have NOT pushed yet. Which statements are correct?

* \[ \] It is safe to amend commits that teammates have already pulled

* \[ \] --amend replaces the last commit with a new one that has a different hash

* \[ \] git commit --amend -m "New text" can also be used to fix a typo in the message

* \[ \] git add file.js followed by git commit --amend --no-edit adds the file to that commit

* \[ \] --amend permanently discards all uncommitted changes in your working directory