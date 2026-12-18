# Lesson 8. Git Commands: git add, git remote, git checkout, git commit, git push, git pull

## Summary

Mastering Git commands is essential for effective version control and collaboration in modern software development. These commands form the foundation of Git workflow and enable developers to track changes, manage branches, and collaborate seamlessly with team members. This comprehensive guide covers the essential Git commands that every developer needs to know, from basic file staging to advanced collaboration workflows.

### Plan

- Introduction
- `git add` - Staging area, file staging, selective staging
- `git remote` - Remote repositories, adding remotes, managing connections
- `git checkout` - Branch switching, creating branches, detached HEAD
- `git commit` - Snapshots, commit messages, commit history
- `git push` - Uploading changes, upstream tracking
- `git pull` - Downloading changes, merge conflicts
- Git Workflow - Command workflow, best practices
- Everyday Git Cheat Sheet
- How to Fix Common Situations
- Common Beginner Mistakes
- Summary
- Practical Exercises
- Self-check Quiz (Quiz 8: Essential Git Commands)

---

## Introduction

Mastering Git commands is essential for effective version control and collaboration in modern software development. These commands form the foundation of Git workflow and enable developers to track changes, manage branches, and collaborate seamlessly with team members.

> **In simple words:** Think of sending parcels. `git add` puts items into the box (the staging area), `git commit` seals the box and writes a label on it (the message), `git push` ships the box to the shared warehouse (GitHub), `git pull` brings the new boxes from the warehouse to you, `git remote` is the warehouse's address in your address book, and `git switch` / `git checkout` moves you between separate workbenches (branches).

---

## `git add` - Staging area, file staging, selective staging

### Git Staging Area

The staging area is where you prepare changes before committing them, serving as an intermediate step between your working directory and the repository. Understanding the staging area is crucial for Git workflow as it allows you to review and organize your changes before making them permanent in the repository.

**Key Characteristics:**

- **Intermediate step** between working directory and repository provides a buffer for organizing changes before committing
- **Review changes** before committing allows you to carefully select what changes to include in each commit
- **Organize related changes** together enables you to group related modifications into logical commits
- **Selective staging** of files gives you fine-grained control over what changes to include in each commit
- **Three-state system** with working, staged, and committed states provides clear workflow progression

```bash
# Check current status
git status

# Stage specific file
git add filename.js

# Stage all files
git add .

# Stage files by pattern (quotes let Git match .js files in subfolders too)
git add '*.js'

# Unstage files
git restore --staged filename.js
```

### `git add` Command

Use `git add` to move files from working directory to staging area, preparing them for commit.

**Key Features:**

- **Copies the current version of files to the staging area**, preparing them for commit (if you edit a file again after `git add`, run `git add` again)
- **Selective file staging** allows you to choose specific files or patterns to stage
- **Pattern-based staging** enables you to stage multiple files using wildcards and patterns
- **Unstaging capabilities** allow you to remove files from staging if needed
- **Status checking** helps you see what's currently staged and ready for commit

```bash
# Stage specific file
git add index.html

# Stage multiple files
git add file1.js file2.js file3.js

# Stage all changes in the current folder and its subfolders (new, modified and deleted files)
git add .

# Stage all JavaScript files in the current folder
git add *.js
# ...and in all subfolders (quoted, so Git expands the pattern, not the shell)
git add '*.js'

# Stage all files in a directory
git add src/

# Check what's staged
git status

# Unstage a file
git restore --staged index.html
```

---

## `git remote` - Remote repositories, adding remotes, managing connections

### `git remote` Command

`git remote` manages connections to remote repositories, enabling collaboration and backup of your code.

**Key Features:**

- **Manages remote repository connections** by storing short names (like `origin`) for remote URLs. It does not store passwords: authentication is handled separately (see **`git push`** below)
- **Default remote name** is `"origin"` which is automatically created when cloning repositories
- **Add, list, and remove remotes** provides complete control over repository connections
- **Change remote URLs** allows you to update repository locations or switch between different remote services
- **Essential for collaboration** as it enables multiple developers to work on the same project

```bash
# Add a remote repository (HTTPS URL)
git remote add origin https://github.com/username/repo.git
# ...or with an SSH URL, if you use SSH keys
# git remote add origin git@github.com:username/repo.git

# List all remotes
git remote -v

# Show remote details
git remote show origin

# Change remote URL
git remote set-url origin https://github.com/username/new-repo.git

# Remove remote
git remote remove origin

# Rename remote
git remote rename origin upstream
```

---

## `git checkout` - Branch switching, creating branches, detached HEAD

### `git checkout` Command

`git checkout` switches between different versions of files and branches, making it one of the most versatile Git commands.

**Key Features:**

- **Switch between branches** allows you to move between different development lines
- **Create new branches** enables you to start new features or experiments
- **Restore files to previous states**: `git checkout -- file` throws away your uncommitted changes in that file (they cannot be recovered)
- **Navigate commit history** allows you to explore different points in your project's development (this puts you in "detached HEAD" state, see below)
- **Modern alternative**: since Git 2.23, `git checkout` is split into two clearer commands: `git switch` (branches) and `git restore` (files)

```bash
# Switch to existing branch
git checkout main

# Create and switch to new branch
git checkout -b feature-branch

# Switch to previous branch
git checkout -

# Restore file to last committed state (DISCARDS uncommitted changes!)
git checkout -- filename.js

# Switch to specific commit (detached HEAD)
git checkout abc123

# Return to branch from detached HEAD
git checkout main
```

```bash
# Modern equivalents: one command per job
git switch main                 # = git checkout main
git switch -c feature-branch    # = git checkout -b feature-branch
git switch -                    # = git checkout -
git restore filename.js         # = git checkout -- filename.js (discards changes!)
git switch --detach abc123      # = git checkout abc123
```

**Detached HEAD:** `HEAD` is Git's pointer to "where you are now", normally a branch. After `git checkout abc123` you are on a commit, not on a branch: Git says _"HEAD detached at abc123"_. You can look around and run the code, but new commits made here belong to no branch and are easy to lose. To keep them, create a branch (`git switch -c my-fix`); otherwise just go back with `git switch main`.

### Creating and Switching Branches

Branches allow you to work on features independently, enabling multiple developers to work on different features without interfering with each other.

**Key Benefits:**

- **Create new branches for features** allows you to isolate new development work from the main codebase
- **Switch between branches** enables you to move between different development contexts
- **Isolated development** ensures that experimental work doesn't affect stable code
- **Merge changes later** provides a way to integrate completed features back into the main branch
- **Safe experimentation** allows you to try new ideas without risking the main codebase

```bash
# List all branches
git branch

# Create new branch
git branch feature-login

# Switch to branch (or: git switch feature-login)
git checkout feature-login

# Create and switch in one command (or: git switch -c feature-registration)
git checkout -b feature-registration

# Switch back to main (or: git switch main)
git checkout main

# Delete branch (you must be on a different branch)
git branch -d feature-login   # refuses if the branch has unmerged commits
git branch -D feature-login   # force delete (unmerged commits are lost)
```

---

## `git commit` - Snapshots, commit messages, commit history

### `git commit` Command

`git commit` creates a snapshot of staged changes with a descriptive message, forming the building blocks of Git history.

**Key Features:**

- **Creates snapshot of staged changes** captures the current state of all staged files
- **Requires a message**: pass it with `-m "..."`, otherwise Git opens a text editor (Vim by default: type the message, press `Esc`, type `:wq` and Enter)
- **Generates unique commit hash** provides a unique identifier for each commit
- **Builds project history** creates a complete timeline of your project's development
- **Can be amended if needed** allows you to modify the last commit, as long as it has not been pushed yet

```bash
# Commit with message
git commit -m "Add user authentication feature"

# Commit with detailed message
git commit -m "fix: resolve login validation bug

- Updated email validation regex
- Added error handling for empty fields
- Improved user feedback messages"

# Amend last commit (only if it has NOT been pushed yet)
git commit --amend -m "Updated commit message"

# View commit history
git log --oneline
```

### Commit Message Best Practices

Good commit messages make project history readable and maintainable, serving as documentation for your project's evolution.

**Best Practices:**

- **Use imperative mood** with "Add feature" not "Added feature" to maintain consistency
- **Keep first line under about 50 characters** (72 at most) for better readability in log views and on GitHub
- **Use detailed body for complex changes** to provide context and explanation
- **Reference issues and pull requests** to connect commits to project management
- **Be consistent with team conventions** to maintain uniform project history. Many teams use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): a lowercase type prefix such as `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, or `chore:`

```bash
# Good commit messages
git commit -m "Add user registration form"
git commit -m "fix: handle null values in data processing"
git commit -m "feat: improve error messages for validation"

# Detailed commit message
git commit -m "refactor: optimize database queries

- Replaced N+1 queries with joins
- Added database indexes for frequently queried fields
- Reduced query time by 60%
- Closes #123"
```

---

## `git push` - Uploading changes, upstream tracking

### `git push` Command

`git push` uploads local commits to remote repository, making them available to other team members and creating a backup of your work.

**Key Features:**

- **Uploads local commits to remote** transfers your local changes to the remote repository
- **Makes changes available to others** enables team members to see and use your changes
- **Creates backup of your work** ensures your changes are safely stored remotely
- **Requires remote repository** needs a configured remote to push changes
- **Can set upstream tracking** simplifies future push and pull operations
- **Rejected if the remote has commits you don't have** (_"Updates were rejected... fetch first"_): run `git pull` first, then push again

> **Authentication:** GitHub does **not** accept your account password for `git push` over HTTPS. Use one of these instead: **Git Credential Manager** (included in Git for Windows; it opens a browser login once and remembers it), the GitHub CLI (`gh auth login`), a Personal Access Token pasted when Git asks for a password, or an SSH key with a remote URL like `git@github.com:username/repo.git`.

```bash
# Push to remote branch
git push origin main

# Push and set upstream tracking
git push -u origin feature-branch

# Push all branches
git push --all origin

# Force push: overwrite the remote branch with your local history (dangerous!)
git push --force-with-lease origin feature-branch  # safer: refuses if someone else pushed meanwhile
git push --force origin main                        # avoid: can silently delete teammates' commits

# Push tags
git push origin --tags

# Check what will be pushed
git push --dry-run origin main
```

### Upstream Tracking

Upstream tracking links local branches to remote branches, simplifying future push and pull operations.

**Key Benefits:**

- **Links local branch to remote branch** establishes a relationship between local and remote branches
- **Simplifies push/pull commands** allows you to use `git push` and `git pull` without specifying remote and branch
- **Set with `-u` flag** during the first push to establish tracking
- **View with `git branch -vv`** shows which remote branch each local branch is tracking
- **Essential for workflow efficiency** reduces the need to specify remote and branch names repeatedly

```bash
# Set upstream tracking when pushing
git push -u origin feature-branch

# Set upstream for existing branch
git branch --set-upstream-to=origin/main main

# View tracking information
git branch -vv

# Push without specifying remote/branch
git push

# Pull without specifying remote/branch
git pull
```

---

## `git pull` - Downloading changes, merge conflicts

### `git pull` Command

`git pull` downloads and merges changes from remote repository, keeping your local repository up to date with the latest work from other team members. It combines `git fetch` (download new commits without touching your files) and `git merge` (or `git rebase`, if you choose so) in one command.

If both you and the remote have new commits, modern Git stops with _"fatal: Need to specify how to reconcile divergent branches"_. Choose a strategy once: `git config --global pull.rebase false` (merge: the classic behavior, simplest for beginners) or `git config --global pull.rebase true` (rebase: your commits are replayed on top of the remote ones, giving a straight history).

**Key Features:**

- **Downloads changes from remote** retrieves the latest commits from the remote repository
- **Merges changes into current branch** integrates remote changes with your local work
- **Keeps local repository updated** ensures you have the latest changes from your team
- **Combines fetch and merge (or rebase)** performs both operations in a single command
- **May require conflict resolution** when changes conflict with your local work

```bash
# Pull changes from remote
git pull origin main

# Pull and rebase instead of merge
git pull --rebase origin main

# Fetch from all remotes (still merges only into the current branch)
git pull --all

# Pull specific branch
git pull origin feature-branch

# Check what will be pulled
git fetch origin               # download only, your files do not change
git log HEAD..origin/main      # commits on origin/main that you don't have yet
```

### Merge Conflicts

Merge conflicts occur when Git cannot automatically merge changes, requiring manual resolution when the same lines are modified in different ways.

**Key Characteristics:**

- **Occur when same lines are modified differently** by different developers or branches
- **Require manual resolution** as Git cannot automatically determine which changes to keep
- **Marked with conflict markers** that clearly show the conflicting sections
- **Must be resolved before completing merge** to ensure the code compiles and works correctly
- **Common in collaborative development** especially when multiple people work on the same files

**How to read the markers** that Git writes into the conflicting file:

- from `<<<<<<< HEAD` to `=======`: **your** version (the current branch)
- from `=======` to `>>>>>>> ...`: the **incoming** version (the branch name or commit hash you are merging)
- To resolve: edit the file so it contains the final code you want (one version, the other, or a mix), **delete all three marker lines**, then `git add` and `git commit`. VS Code shows buttons _Accept Current / Accept Incoming / Accept Both_ above each conflict.
- Changed your mind? `git merge --abort` returns everything to the state before the merge.

```bash
# When conflict occurs during pull
git pull origin main
# CONFLICT (content): Merge conflict in filename.js
# Automatic merge failed; fix conflicts and then commit the result.

# git status lists the file under "Unmerged paths: both modified"
git status

# The file now contains conflict markers:
<<<<<<< HEAD
let name = "John";
=======
let name = "Jane";
>>>>>>> origin/main

# Edit the file: keep the final version, remove the markers
let name = "John"; // Keep local version

# Stage resolved file
git add filename.js

# Complete merge
git commit -m "Resolve merge conflict in filename.js"
```

---

## Git Workflow - Command workflow, best practices

### Daily Workflow

- **Pull latest changes** at the start of each day to ensure you have the most recent updates
- **Create feature branch** for new work to isolate changes from the main branch
- **Make changes and commit** regularly with descriptive commit messages
- **Push branch to remote** to backup your work and make it available for review
- **Create pull request** to propose changes for team review
- **Merge after review** once changes are approved and tested

```bash
# Start of day
git switch main                 # or: git checkout main
git pull origin main

# Start new feature
git switch -c feature-user-profile   # or: git checkout -b feature-user-profile
# ... make changes ...
git status                      # check what you are about to commit
git add .
git commit -m "Add user profile page"
git push -u origin feature-user-profile

# Open a Pull Request on GitHub. After review, it is merged there
# (the "Merge pull request" button). Then update your local main:
git switch main
git pull origin main
git branch -d feature-user-profile   # delete the finished local branch
```

### Best Practices

- **Write clear commit messages** that explain what changed and why
- **Make small, focused commits** that address single issues or features
- **Pull before pushing** to ensure you have the latest changes before sharing your work
- **Use meaningful branch names** that clearly describe the purpose of each branch
- **Review changes before committing** to ensure quality and catch errors early

```bash
# Good practices
git pull origin main          # Always pull first
git add specific-files.js     # Stage specific files
git commit -m "Clear message" # Descriptive messages
git push origin feature-name  # Push to feature branch

# Avoid these
git add .                     # Staging everything without checking git status first
git commit -m "fix"           # Vague messages
git push --force              # Force pushing to a shared branch
```

---

## Everyday Git Cheat Sheet

| Command                                       | What it does                                                         |
| :-------------------------------------------- | :------------------------------------------------------------------- |
| `git status`                                  | Show changed, staged and untracked files                             |
| `git add <file>` / `git add .`                | Stage changes for the next commit                                    |
| `git commit -m "message"`                     | Save the staged changes as a commit                                  |
| `git remote -v`                               | List remotes and their URLs                                          |
| `git remote add origin <url>`                 | Connect the local repository to a remote one                         |
| `git push -u origin <branch>`                 | First push of a branch, and remember it as upstream                  |
| `git push`                                    | Push the current branch to its upstream                              |
| `git fetch`                                   | Download new commits without changing your files                     |
| `git pull`                                    | `git fetch` + merge (or rebase) into the current branch              |
| `git switch <branch>` / `git switch -c <new>` | Switch to a branch / create one and switch to it                     |
| `git restore <file>`                          | Discard uncommitted changes in a file                                |
| `git restore --staged <file>`                 | Unstage a file (the changes stay)                                    |
| `git merge <branch>` / `git merge --abort`    | Merge a branch into the current one / cancel a conflicted merge      |
| `git stash` / `git stash pop`                 | Put uncommitted changes aside / bring them back                      |
| `git log --oneline --graph --all`             | Show the history of all branches as a graph                          |
| `git revert <hash>`                           | Create a new commit that undoes an old one (safe for pushed commits) |
| `git reset --soft HEAD~1`                     | Undo the last commit, keep its changes staged                        |

---

## How to Fix Common Situations

- **Forgot to add a file to the last commit** (not pushed yet): `git add forgotten.js`, then `git commit --amend --no-edit`.
- **Committed to the wrong branch** (for example to `main` instead of a feature branch, not pushed yet):
  ```bash
  git status                 # make sure there are no uncommitted changes
  git branch feature-login   # 1. a new branch now points to your commit
  git reset --hard HEAD~1    # 2. move main back by one commit (the commit stays on feature-login)
  git switch feature-login   # 3. continue on the right branch
  ```
  If the right branch already exists: `git switch right-branch`, `git cherry-pick <commit-hash>`, `git switch main`, `git reset --hard HEAD~1`.
- **Started working on the wrong branch, nothing committed yet:** `git switch -c new-branch` (uncommitted changes come with you), or `git stash`, `git switch right-branch`, `git stash pop`.
- **Merge conflict:** run `git status` to see the conflicting files, open each one, keep the code you want between the `<<<<<<<`, `=======` and `>>>>>>>` markers and delete the markers, then `git add <file>` and `git commit --no-edit`. To cancel instead: `git merge --abort`.
- **Push rejected ("fetch first" / "non-fast-forward"):** someone pushed before you. Run `git pull`, resolve conflicts if any, then `git push`. Do not "fix" it with `--force`.
- **Pushed a bad commit:** `git revert <commit-hash>` and push. It adds a new commit that undoes the bad one, without rewriting history that teammates already have.
- **Undo the last local commit:** `git reset --soft HEAD~1` keeps the changes staged so you can fix and re-commit.

> **Warning:** `git reset --hard`, `git restore <file>`, and `git checkout -- <file>` delete uncommitted changes **permanently**—there is no undo. `git push --force` overwrites the remote branch for everybody. Run `git status` first, and never rewrite history (`--amend`, `rebase`, `reset`) of commits that are already pushed to a shared branch.

---

## Common Beginner Mistakes

- **Typing your GitHub password for `git push`:** it is rejected. Use Git Credential Manager, `gh auth login`, a Personal Access Token, or SSH.
- **Working directly on `main`:** create a feature branch for every task and merge it through a pull request.
- **Committing conflict markers:** search for `<<<<<<<` before committing; a file with markers won't even run.
- **Thinking `git pull` only downloads:** it also merges (or rebases) into your current branch; use `git fetch` to only download.
- **Force pushing to a shared branch:** it can delete teammates' commits; if you must rewrite your own branch, use `--force-with-lease`.
- **Using `git reset --hard` without checking `git status`:** uncommitted work is lost with no undo.

---

## Practical Exercises

### Exercise 1: Practice Basic Git Commands

**Task:** Set up a project and practice the most commonly used Git commands in sequence.

```bash
# Initialize repository
git init my-project
cd my-project

# Create initial files
echo "# My Project" > README.md
echo "console.log('Hello World');" > app.js

# Add and commit files
git add .
git commit -m "Initial commit with README and app.js"

# Create a feature branch
git checkout -b feature-login
echo "function login() { return true; }" > login.js
git add login.js
git commit -m "Add login functionality"

# Switch back to main and merge
git checkout main
git merge feature-login
git log --oneline
```

### Exercise 2: Work with Remote Repositories

**Task:** Create a local repository, add a remote (create an empty `remote-project` repo on GitHub first), and practice push/pull operations.

```bash
# Create local repository
git init local-project
cd local-project
echo "# Remote Project" > README.md
git add README.md
git commit -m "Add README"

# Add remote (replace with your GitHub repo)
git remote add origin https://github.com/username/remote-project.git
git branch -M main   # rename the current branch to main
git push -u origin main

# Clone the repository
cd ..
git clone https://github.com/username/remote-project.git cloned-project
cd cloned-project

# Make changes and push
echo "Updated content" >> README.md
git add README.md
git commit -m "Update README"
git push origin main

# Bonus: bring the update into the first folder
cd ../local-project
git pull
```

### Exercise 3: Handle Git Conflicts

**Task:** Create a situation with merge conflicts and learn how to resolve them.

```bash
# Create repository with initial content
git init conflict-project
cd conflict-project
printf "Line 1\nLine 2\nLine 3\n" > file.txt
git add file.txt
git commit -m "Add initial file"

# Create feature branch and modify file
git checkout -b feature-a
printf "Line 1\nLine 2 - Modified by Feature A\nLine 3\n" > file.txt
git add file.txt
git commit -m "Modify file in feature-a"

# Create another feature branch with different changes
git checkout main
git checkout -b feature-b
printf "Line 1\nLine 2 - Modified by Feature B\nLine 3\n" > file.txt
git add file.txt
git commit -m "Modify file in feature-b"

# Try to merge feature-a into feature-b (causes conflict)
git merge feature-a

# Resolve conflict manually (keep final text, delete markers)
printf "Line 1\nLine 2 - Modified by Feature A and B\nLine 3\n" > file.txt
git add file.txt
git commit -m "Resolve merge conflict"
git log --oneline --graph
```

### Exercise 4: Use Advanced Git Commands

**Task:** Use advanced Git commands like `stash`, `rebase`, and `reset` to manage your repository.

```bash
# Create repository with multiple commits
git init advanced-project
cd advanced-project
echo "Initial content" > file.txt
git add file.txt
git commit -m "Initial commit"

echo "More content" >> file.txt
git add file.txt
git commit -m "Add more content"

# Make changes and stash them
echo "Temporary changes" >> file.txt
git stash
git status
git stash pop

# Commit the changes
git add file.txt
git commit -m "Add temporary changes"

# Use rebase to squash the last 2 commits into one
git rebase -i HEAD~2
# (Change "pick" in the second line to "squash", save and close)

# Use reset to undo last commit (changes stay staged)
git reset --soft HEAD~1
git status
git commit -m "Add more and temporary content"

# View log
git log --oneline --graph --all
```

### Exercise 5: Create a Git Workflow

**Task:** Create a complete local Git workflow (a simplified "Git Flow") with `main`, `develop`, feature, and release branches, plus a version tag.

```bash
git init workflow-project
cd workflow-project
echo "# Workflow Project" > README.md
git add README.md
git commit -m "Initial commit"

# Create development branch
git checkout -b develop
echo "Development features" > dev-features.txt
git add dev-features.txt
git commit -m "Add development features"

# Create feature branch
git checkout -b feature/user-auth
echo "User authentication" > auth.js
git add auth.js
git commit -m "Add user authentication"

# Merge feature to develop
git checkout develop
git merge feature/user-auth

# Create release branch
git checkout -b release/v1.0.0
echo "Version 1.0.0" > VERSION
git add VERSION
git commit -m "Prepare release v1.0.0"

# Tag the release
git tag -a v1.0.0 -m "Release version 1.0.0"

# Merge to main
git checkout main
git merge release/v1.0.0

# View complete workflow
git log --oneline --graph --all
git tag -l
```

---

## Quiz 8: Essential Git Commands

### 1. You accidentally staged `config.local.js` but want to keep your edits in the file. Which command removes it from the staging area without discarding the changes?

- [ ] `git checkout -- config.local.js`
- [ ] `git restore config.local.js`
- [ ] **`git restore --staged config.local.js`**
- [ ] `git reset --hard HEAD`

### 2. Which statements about `git pull` and `git fetch` are correct? (Select all that apply)

- [ ] **After `git fetch origin`, `git log HEAD..origin/main` shows commits you do not have yet**
- [ ] **`git pull` downloads new commits and then merges (or rebases) them into the current branch**
- [ ] **`git fetch` downloads new commits from the remote without changing your working files**
- [ ] `git pull` only downloads data and never modifies your current branch
- [ ] `git fetch` automatically resolves merge conflicts

### 3. A teammate pushed to `main` after your last pull. Your `git push origin main` is rejected with a "fetch first" message. What is the appropriate next step?

- [ ] Run `git push --force origin main` to overwrite the remote branch
- [ ] Delete the local repository and clone it again, losing your commits
- [ ] **Run `git pull`, resolve any conflicts, and then push again**
- [ ] Run `git remote remove origin` and add it back

### 4. You run `git add app.js`, then edit `app.js` again and immediately run `git commit -m "Update app"`. What ends up in the commit?

- [ ] Both versions of `app.js`, stored as two separate commits
- [ ] The latest version of `app.js`, because commit always reads files from the working directory
- [ ] Nothing, because Git refuses to commit a file that changed after staging
- [ ] **The version of `app.js` as it was when you ran `git add`; the later edits stay unstaged**

### 5. A merge stops with a conflict in `user.js`. Which actions are part of a correct resolution? (Select all that apply)

- [ ] Commit the file with the markers left in place; Git removes them automatically on push
- [ ] **Stage the resolved file with `git add user.js` and then create the commit**
- [ ] Run `git push --force` so that the remote version wins the conflict
- [ ] **Use `git merge --abort` if you decide to cancel the merge and return to the previous state**
- [ ] **Edit `user.js` so it contains the final code and delete the `<<<<<<<`, `=======` and `>>>>>>>` lines**

### 6. You ran `git checkout a1b2c3d` to inspect an old commit and then made a quick fix commit there. How do you make sure this new commit is not lost?

- [ ] Run `git commit --amend` so that Git attaches the commit to the previous branch
- [ ] Run `git push` immediately; detached commits are uploaded automatically
- [ ] **Create a branch at the current position, for example with `git switch -c my-fix`**
- [ ] Nothing is needed; commits made in detached HEAD are added to `main`

### 7. You already pushed a commit with a bug to a shared `main` branch. Which approach undoes it without rewriting history that teammates already have?

- [ ] `git rebase -i HEAD~2` to drop the commit, then push
- [ ] `git reset --hard HEAD~1` followed by `git push --force`
- [ ] `git commit --amend` followed by `git push --force`
- [ ] **`git revert <hash>` followed by `git push`**
