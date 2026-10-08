# Getting Started with Git and GitHub

# Command Cheat Sheet

## Setup and Configuration

| Command | Description | Example |
|---|---|---|
| `git --version` | Displays the current Git version installed on your system | `git --version` |
| `git config --global user.email` | Sets a global email for Git (run before committing) | `git config --global user.email "your.email@example.com"` |
| `git config --global user.name` | Sets a global username for Git (run before committing) | `git config --global user.name "Your Name"` |
| `gh auth login` | Authenticates your GitHub account in the GitHub CLI (via web browser or token) | `gh auth login` |

## Basic CLI Commands

| Command | Description | Example |
|---|---|---|
| `mkdir` | Make a new directory | `mkdir MyRepository` |
| `cd` | Navigate into a specific directory | `cd MyRepository` |

## Creating and Cloning Repositories

| Command | Description | Example |
|---|---|---|
| `git init` | Creates a new local Git repository in the specified directory | `git init <directory>` |
| `git clone` | Creates a copy of a remote repository on your local machine | `git clone <repository-url>` |

## Staging, Committing, and Inspecting

| Command | Description | Example |
|---|---|---|
| `git add` | Moves changes from the working directory to the staging area | `git add sample.md` |
| `git add .` | Stages all new or changed files in the current directory and subdirectories | `git add .` |
| `git add -A` | Stages all changes in the entire working tree, regardless of your current directory | `git add -A` |
| `git commit` | Takes staged snapshots of changes and commits them to the project | `git commit -m "Your commit message here"` |
| `git status` | Shows the state of your working directory and the staged snapshot of changes | `git status` |
| `git log` | Browse previous changes to a project | `git log -p filename` |
| `git diff` | Identify and compare changes | `git diff example.txt` |
| `git diff HEAD~1 HEAD` | Difference between the last and second-last commits | `git diff HEAD~1 HEAD` |
| `git diff <branch-1> <branch-2>` | Compares the specified branches | `git diff <branch-1> <branch-2>` |

## Branching and Merging

| Command | Description | Example |
|---|---|---|
| `git branch` | Lists branches | `git branch` |
| `git branch <new-branch>` | Creates an isolated branch to make changes | `git branch <new-branch>` |
| `git branch -d <branch-name>` | Deletes a branch | `git branch -d <branch-name>` |
| `git checkout` | Switch to an existing branch | `git checkout <existing-branch>` |
| `git checkout main` | Switch to the main branch | `git checkout main` |
| `git switch` | Move between branches (or create and switch to a new one) | `git switch <branch-name>` |
| `git merge` | Merges changes from another branch into the current (active) branch | `git merge feature_branch` |
| `git merge upstream/main` | Merges changes from `upstream/main` into the current branch | `git merge upstream/main` |

## Undoing Changes

| Command | Description | Example |
|---|---|---|
| `git reset` | Undoes changes made to files in your working directory | `git reset HEAD~1` |
| `git reset --hard HEAD` | Discards all changes in the working directory and staging area; resets to the last commit | `git reset --hard HEAD` |
| `git revert` | Undoes a commit by applying a new commit (used to undo botched commits) | `git revert HEAD` |
| `git restore` | Discards or resets changes in files from the staging area or a specific commit | `git restore <file>` |
| `git restore --staged` | Unstages a file (removes it from the staging area) | `git restore --staged <file>` |
| `git restore --source` | Restores a file from a specific commit | `git restore --source <commit> <file>` |
| `git rerere` | Reuses recorded resolution of previously resolved merge conflicts | `git rerere` / `git rerere diff` |

> **Warning:** `git reset --hard HEAD` permanently deletes all uncommitted changes in both the staging area and working directory. They cannot be recovered. Commit or back up your work first.

> **Note:** For `git rerere` to work, set `git config --global rerere.enabled true`. It only applies to conflicts resolved using the same branch and commit.

## Remote Repositories

| Command | Description | Example |
|---|---|---|
| `git remote` | Manage a set of tracked repositories (lists remote names) | `git remote` |
| `git remote -v` | Lists remotes associated with the local repository, with their URLs | `git remote -v` |
| `git remote add origin` | Adds a remote named "origin" with the specified URL | `git remote add origin https://github.com/yourusername/your-repo.git` |
| `git remote add upstream` | Adds the original repository as a remote labeled "upstream" | `git remote add upstream https://github.com/original/repo.git` |
| `git remote rename` | Renames a remote (current name, then new name) | `git remote rename origin new-origin` |
| `git remote rm` | Removes a remote with the specified name | `git remote rm origin` |
| `git fetch` | Downloads changes from a remote to your local repo **without merging** | `git fetch <options> <remote name> <branch name>` |
| `git fetch upstream` | Grabs upstream branches | `git fetch upstream main:upstream-main` |
| `git pull` | Transfers changes from the remote repo to your local repo **and merges** them | `git pull origin main` |
| `git pull upstream` | Pulls changes from the "upstream" repository into the current branch | `git pull upstream main` |
| `git pull downstream` | Pulls changes from the main branch of a downstream repository | `git pull downstream main` |
| `git push` | Pushes all committed changes into the remote repository | `git push origin your_branch_name` |
| `git push -u origin main` | Pushes the main branch (including merged changes) to the remote repository | `git push -u origin main` |

## Patches and Email Workflow

| Command | Description | Example |
|---|---|---|
| `git format-patch` | Generates patches for email submission (Linux kernel-style workflow) | `git format-patch -n <number_of_commits>` |
| `git request-pull` | Creates a summary of pending changes for your upstream to pull | `git request-pull origin/main your-branch` |
| `git send-email` | Sends a collection of patches as emails | `git send-email --to recipient@example.com patches/*.patch` |
| `git am` | Applies patches emailed to the repository | `git am < patchfile.patch` |

## Server and Hosting Commands

| Command | Description | Example |
|---|---|---|
| `git daemon` | Allows anonymous download from the repository (exposes repos via the Git:// protocol) | `git daemon --reuseaddr --verbose` |
| `git instaweb` | Sets up a web front-end to browse Git repositories | `git instaweb -p 8080` |
| `git http-backend` | Server-side implementation of Git-over-HTTP, allowing both fetch and push services | `git clone --bare /path/to/repos/myrepo.git` then `cd myrepo.git` then `git update-server-info` |
| `git-shell` | Restricted login shell for shared central repository users | `sudo usermod -s /usr/bin/git-shell gituser` |

---

# Course Glossary

| Term | Definition |
|---|---|
| **Branch** | A separate line of development that allows to work on features or fixes independently. |
| **Clone** | A local copy of the remote Git repository on the computer. |
| **Cloning** | A process of creating a copy of the project's code and its complete version history from the remote repository on the local machine. |
| **Commit** | A snapshot of the project's current state at a specific point in time, along with a description of the changes made. |
| **Continuous delivery (CD)** | The automated movement of software through the software development lifecycle. |
| **Continuous integration (CI)** | A software development process in which developers integrate new code into the code base at least once a day. |
| **Developer** | A computer programmer who is responsible for writing code. |
| **Distributed version control system (DVCS)** | A system that keeps track of changes to code, regardless of where it is stored. It allows multiple users to work on the same codebase or repository, mirroring the codebase on their computers if needed, while the distributed version control software helps manage synchronization amongst the various codebase mirrors. |
| **Fork** | A copy of a repository. You can fork a repository to use it as the base for a new project or to work on a project independently. |
| **Forking** | Forking creates a copy of a repository on which one can work without affecting the original repository. |
| **Git** | Free and open-source software distributed under the GNU General Public License. It is a distributed version control system that allows users to have a copy of their own project on their computer anywhere in the world. |
| **GitHub** | A web-based hosting service for Git repositories. |
| **GitHub branches** | A branch stores all files in GitHub. Branches are used to isolate changes to code. When the changes are complete, they can be merged back into the main branch. |
| **GitLab** | A complete DevOps platform delivered as a single application. It provides access to Git repositories, controlled by source code management. |
| **Integrator** | A role that is responsible for managing changes made by developers. |
| **Main branch** | A branch that stores the deployable version of your code. The main branch is created by default and is definitive. |
| **Merge** | A process to combine changes from one branch to another, typically merging a feature branch into the main branch. |
| **Origin** | The default name for the remote repository that a local repository is connected to. |
| **Pull request** | A process used to request that someone reviews and approves your changes before they become final. |
| **Remote repositories** | Repositories that are stored elsewhere. They can exist on the internet, on your network, or on your local computer. |
| **Repository** | A data structure for storing documents, including application source code. It contains the project folders that are set up for version control. |
| **Repository administrator** | A role that is responsible for configuring and maintaining access to the repository. |
| **SSH protocol** | A method for secure remote login from one computer to another. |
| **Staging area** | An area where commits can be formatted and reviewed before completing the commit. |
| **Upstream** | The original repository from which a forked repository was created. |
| **Version control** | A system that allows you to keep track of changes to your documents. This process allows you to recover older versions of the documents if any mistakes are made. |
| **Working directory** | A directory in your file system that contains files and subdirectories on your computer that are associated with a Git repository. |