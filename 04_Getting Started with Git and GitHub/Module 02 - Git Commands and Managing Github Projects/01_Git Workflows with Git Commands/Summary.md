# Summary: Git Workflows with Git Commands

## Key Takeaways

- GitHub has over **100 million** repositories.
- You can **clone** a repository and sync changes back to the original.
- You can also **fork** a repository and use it as the base for a new project, or work on that project independently.

## Steps in a GitHub Workflow

1. **Clone** the remote repository or **initialize** a Git repository.
2. Move files to a **staging area**.
3. Perform an **initial commit**.
4. **Create a branch** and work on it.
5. Add files to the staging area and **commit**.
6. **Push** local commits to the remote repository.
7. **Create a pull request** for review and merging.
8. Use the **pull** operation to update the local repository.

## Roles in Managing a Project

Multiple roles are involved in managing a project: **Developer, Integrator, and Repository Administrator**.

| Role | Description |
|---|---|
| **Developer** | Working in a group project, uses commands like `git clone`, `git pull`, `git fetch`, `git push`, and `git request-pull`, in addition to the ones needed by a standalone developer. |
| **Integrator** | Reviews and integrates changes made by others. Uses commands like `git pull`, `git revert`, and `git push`, in addition to the ones needed by participants. |
| **Repository Administrator** | Structures how the repository is organized and how users interact with it. Also configures the servers needed for accessing the web services and documentation, defines email and index settings, and manages the look and feel of the application. |

## Various Git Commands

| Git Command | Purpose / Usage |
|---|---|
| `git init` | Initialize a Git repository |
| `git checkout` | Work with branches |
| `git revert` | Revert changes |
| `git format-patch` | Create patches |
| `git fetch upstream` | Fetch changes from the upstream repository |
| `git status` | Check repository status |
| `git merge` | Merge branches |
| `git config --global user.email` | Configure Git email |
| `git request-pull` | Create a request for changes |
| `git merge upstream/main` | Merge changes from upstream main |
| `git add .` | Add changes to the staging area |
| `git clone` | Clone a repository |
| `git config --global user.name` | Configure Git username |
| `git send-email` | Send patches through email |
| `git pull upstream` | Pull changes from upstream |
| `git commit` | Commit changes |
| `git pull` | Pull changes from a remote repository |
| `git remote -v` | Display remote repositories and their URLs |
| `git am` | Apply patches |
| `git web` | Git command listed in the source |
| `git log` | View commit history |
| `git push` | Push changes to a remote repository |
| `git remote rename` | Rename a remote repository |
| `git daemon` | Expose repositories through the Git protocol |
| `git instaweb` | Launch a web interface for browsing repositories |
| `git reset` | Reset changes |
| `git --version` | Display Git version |
| `git remote add origin` | Add the origin remote repository |
| `git remote -v` | Display remote repositories and their URLs |
| `git-pull downstream` | Git command listed in the source |
| `git branch` | Work with branches |
| `git diff` | Compare changes |
| `git remote` | List remote repositories |
| `git remote add upstream` | Add the upstream remote repository |
| `git-rerere` | Git command listed in the source |