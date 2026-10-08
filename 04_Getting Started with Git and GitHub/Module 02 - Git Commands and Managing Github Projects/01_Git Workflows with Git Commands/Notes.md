# 1. Overview of Git Workflows

## Scenario

- Imagine yourself joining a team developing features for an **e-commerce platform**.
- Your task is to add a **product recommendation feature**.
- The team uses **Git and GitHub** for version control and collaboration.
- A clear understanding of Git workflows ensures you can use Git effectively for **version control and collaboration**.
- This knowledge helps you avoid issues such as **code conflicts** and **unintentionally overriding a team member's work**.

## Workflow: Joining an Existing Project

### 1. Clone the Repository

- The first step is **cloning** a repository that your team has hosted on GitHub.
- **Cloning** creates a copy of the project's code, and its complete **version history**, from the remote repository onto your local computer.
- The connection established during cloning enables you to **push** code changes to the remote repository.
- You can also **pull** any changes from the remote repository to your local repository and update it.

### 2. Create a Branch

- You can implement the product recommendation feature by updating the project files in your local repository.
- As a developer, you might try multiple ways to code the feature — you may not want the changes to affect the **main branch** until the code is ready.
- A good practice is to **create a branch** from the main branch, then work on the newly created branch.
- A **branch** in Git is an isolated development space based on the main branch where you can make changes — in this case, add a feature without interfering with the main code base.

### 3. Stage and Commit

- After developing the feature, select the changed files and move them to a **staging area**.
- The **staging area** is a temporary storage space where you collect the selected files before asking Git to save them in the local repository.
- You can now **commit** the files to the newly created branch.
- Committing files allows you to record the changes and ensure your new feature becomes part of the branch.
- When you commit files, including a **commit message** provides context for you and your team members to understand the change.
  - Example: *"implemented product recommendation feature"*

### 4. Push and Create a Pull Request

- The next step is **pushing** the changes in the branch to the remote repository.
- Most often, the code is reviewed by a **maintainer** who is responsible for managing the repository before it is merged into the main branch.
- To merge the branch, you create a **pull request** — a request to the maintainer to review and approve the changes in the branch.
- After the maintainer merges the pull request, the changes in the branch will be reflected in the main branch.
- Similarly, if you have **maintainer access**, you will receive pull requests from your team members and you will review and approve their requests.

## Workflow: Starting a New Project

- There may be situations where you start a project from scratch and intend to collaborate with others.
- You can **initialize** a local project directory as a Git repository so that Git starts tracking changes in your project directory.
- The next step is to select all project files that you want Git to track, move them to a staging area, and then do an **initial commit**.
- After this, you will **create a blank repository** and link your local Git repository to the remote repository.
- Then you will **push** all project files from your local repository to the remote repository.
- Other developers can **clone** the remote repository and follow the regular workflow for updating project files.

## Use Case: Web Application Development Project

- A company assigns a team of **developers, testers, and a product manager** to a new web application development project.
- **Anne**, the lead developer, initializes a Git repository in her working directory.
  - She creates project files, moves them to the staging area, and does the **initial commit**.
  - She then pushes the commit to a **blank remote repository** she created.
- All developers **clone** the remote repository and start working on it by creating branches.
- **John**, one of the developers, is responsible for implementing a **user authentication feature**.
  - He creates a new branch named **User Auth** from the main branch.
  - John completes the feature development and commits to the **User Auth** branch.
  - After thorough testing, he pushes the branch to the remote repository and creates a **pull request**.
  - **Anne** reviews the pull request and approves it to merge the changes into the main branch so other developers can access the changes made by John.
- Similarly, other developers push commits to the remote repository for the features they worked on.
- At this stage, feature development is complete and the project is ready to be released.
  - Anne creates a **release branch** named **Release 1.0** from the main branch in the remote repository.
  - The team **pulls** the changes from the remote repository so that their local repository is up to date.
  - They perform **final testing, bug fixes, and documentation updates** in the Release 1.0 branch.
  - After testing, they commit the changes, push the commits to the remote repository, and create a pull request.
  - Anne reviews and merges the changes into the main branch and **tags the release as Release 1.0**.


## Recap

- When you join an existing project:
  1. First **clone** the remote repository.
  2. Create a **branch** from the main repository and work on the branch.
  3. Add updated files to the **staging area** and commit to the branch.
  4. **Push** commits to the remote repository.
  5. Create a **pull request** to merge the branch into the main branch, which will be **reviewed and approved** by the maintainer.
- When you start a new project:
  1. **Initialize** a local Git repository.
  2. Select the files you want Git to track, move them to a staging area, and perform an **initial commit**.
  3. **Create a blank remote repository** and establish a link with your local repository.
  4. **Push** the changes so other developers can clone this remote repository and follow the regular workflow for updating project files.

---

# 2. Overview of Git Commands

## Introduction

- Git Commands are used for various purposes such as **tracking and saving changes** and **sharing your changes with others**.
- Typically, many of these activities are performed through the **web interface**.
- **Command Line Interface (CLI)** is another option to perform these activities.
- This video covers some general command line commands such as **mkdir, cd**, and some basic Git Commands: **git init, git add, git commit, git log, git branch, git checkout, git merge, and git status**.

## Scenario

- Consider you are a web developer who wants to add a new HTML file to enhance the features of a web application.
- In this scenario, you wish to **experiment with your code** without disturbing the main code.

## Step-by-Step Walkthrough

### Create and Navigate to a Directory

| Command | Description |
|---|---|
| `mkdir MyRepository` | **mkdir** stands for **make directory**. Creates a new directory named **MyRepository**. |
| `cd MyRepository` | Used to **navigate into** a specific directory. |

### Initialize a Repository

| Command | Description |
|---|---|
| `git init` | Creates a new repository in this directory. It sets up the necessary files and data structure for Git to start managing your project's **version control**. |

- You can create a new HTML file with the necessary content — e.g., **index.html**.

### Stage and Commit the File

| Command | Description |
|---|---|
| `git add` | Adds the newly created file to the **staging area**. This command moves changes from the **working directory** to the **staging area**. |
| `git commit -m` | Takes your staged snapshot of changes and saves them to the project with a **descriptive message**. This message explains the purpose of the commit. Example commit message: *"created a new HTML file"*. |

### Review Commit History

| Command | Description |
|---|---|
| `git log` | Enables you to **browse previous changes** made to a project. Running this will display *"created a new HTML file"* in the commit history. |

### Create and Switch to a Branch

- What if you want to experiment with your code, but do not want to disrupt the current flow? Create a **branch**.

| Command | Description |
|---|---|
| `git branch` | Lists, creates, renames, and even deletes branches within a Git repository. Used to work in **isolation** — e.g., create a branch called **code_list**. |
| `git checkout` | Lets you **switch between existing branches**. Used to switch to the newly created branch to start development. |

- You can now make changes to the **index.html** file in the **code_list** branch.

### Stage, Commit, and Review Changes on the Branch

- Once changes are made, run `git add` to add the newly made changes in your file to the staging area.
- Commit the new changes made in the **code_list** branch with a descriptive message, such as: *"updated index.html file in branch"*.
- Browse the commit log in the **code_list** branch using `git log` — output will display *"updated index.html file in branch"*.

### Check Working Directory Status

| Command | Description |
|---|---|
| `git status` | Provides information about the **state of your files** in relation to the repository — shows the status of all changes made in your Git working directory. |

### Merge the Branch

- `git merge` lets you put everything back together and **merge the feature branch with the main branch**.
- In this example:
  1. Use `git checkout` to navigate to the **main branch** first.
  2. Then use `git merge` followed by the branch name — in this case, **code_list**.

## Recap

| Command | Purpose |
|---|---|
| `mkdir` | Create a new directory |
| `cd` | Navigate to a specific directory |
| `git init` | Initiate a Git repository |
| `git add` | Move changes from the working directory to the staging area |
| `git commit` | Commit the changes to the project |
| `git log` | Browse the previous changes |
| `git branch` | Create a new branch |
| `git checkout` | Switch between existing branches |
| `git merge` | Update the branches with the main branch |
| `git status` | See the status of your working directory |

---

# 3. Demo: Working with Branches using Git Commands

## Introduction

- Branches allow you to work on **features, experiments, or fixes** independently in a structured and organized manner.
- The **Git branching workflow** is crucial in version control and collaboration when working on software development projects.
- The workflow allows teams to work on different features, bug fixes, or experiments **in isolation** without disrupting one another's code.

## Step-by-Step Walkthrough

### 1. Clone the Repository

- First, clone the repository so that you can have a copy of it on your local machine.
- Navigate to the GitHub repository, click **Code**, and copy the URL under the **HTTPS** section.

<p align="left">
  <img src="../../Images/clone.jpg" width="950">
</p>

- In the terminal window, change to the target directory.
- To create a copy of the repository, run the `git clone` command with the repository URL.
- Once you have the copy, you can **create branches, make changes, and sync those changes**.
- Change to the directory that was cloned.

<p align="left">
  <img src="../../Images/clone2.jpg" width="650">
</p>


### 2. Create a New Branch

| Command | Description |
|---|---|
| `git branch <branch-name>` | Creates a new branch so that you can work on it without impacting the main code. |

- Example: to create a branch named **PATCH-1-ADDING-HEADERS**.

- The new branch created will be a **copy of the branch you are currently on**.

<p align="left">
  <img src="../../Images/git_branch.jpg" width="550">
</p>

> **Note:** You will not be taken to the newly created branch automatically.

### 3. Switch to the New Branch

| Command | Description |
|---|---|
| `git checkout PATCH-1-ADDING-HEADERS` | Switches to the branch **PATCH-1-ADDING-HEADERS**. |

- Now that you are on the **PATCH-1-ADDING-HEADERS** branch, you can make your changes.
- Example: add a header such as **This is a simple HTML page** to your **index.html** file.

<p align="left">
  <img src="../../Images/switch.jpg" width="750">
</p>

### 4. Check Status and Stage Changes

| Command | Description |
|---|---|
| `git status` | Checks the status of your working directory — highlights the modifications made to your **index.html** file. |
| `git add index.html` | Stages the changes in your **PATCH-1-ADDING-HEADERS** branch — specifies that the changes are now ready to be committed. |

<p align="left">
  <img src="../../Images/git_status.jpg" width="750">
</p>

### 5. Commit the Changes

| Command | Description |
|---|---|
| `git commit -m "Added header"` | Saves your changes with the message **"Added header"**. The `-m` flag adds a message to your changes. |

- Now the changes in the **index.html** file are part of your **PATCH-1-ADDING-HEADERS** branch's history.

<p align="left">
  <img src="../../Images/git commit.jpg" width="750">
</p>

### 6. Merge the Branch into Main

| Command | Description |
|---|---|
| `git checkout main` | Switches back to the **main** branch. You are no longer on the **PATCH-1-ADDING-HEADERS** branch. |
| `git merge PATCH-1-ADDING-HEADERS` | Integrates your changes from the **PATCH-1-ADDING-HEADERS** branch into the **main** branch. |

- The header change from **PATCH-1-ADDING-HEADERS** is now incorporated into the **index.html** file located in the **main** branch.

<p align="left">
  <img src="../../Images/git_merge.jpg" width="750">
</p>

### 7. Push Changes to the Remote Repository

| Command | Description |
|---|---|
| `git push -u origin main` | Pushes the **main** branch, including the changes merged from **PATCH-1-ADDING-HEADERS**, to your remote repository. |
| `git status` | Run finally to ensure the changes have been made and the branch is **up to date**. |

<p align="left">
  <img src="../../Images/git_push.jpg" width="750">
</p>

## Recap

- Started by **listing branches** with the `git branch` command.
- Created the **PATCH-1-ADDING-HEADERS** branch using `git branch PATCH-1-ADDING-HEADERS`.
- Switched to the new branch using `git checkout PATCH-1-ADDING-HEADERS`.
- Made and staged changes using `git status`, `git add index.html`, `git commit -m`.
- Merged **PATCH-1-ADDING-HEADERS** with the main branch using `git checkout main` and `git merge PATCH-1-ADDING-HEADERS`.
- Concluded by pushing the main branch to the remote repository using `git push -u origin main`.

---

# 4. Cloning and Forking GitHub Projects

## Introduction

- GitHub has over **100 million** existing repositories, including some very useful projects.
- Whether you are joining a team or basing your own project on prior work, some of the most powerful tools are **forking** and **cloning** a repository.

| Term | Description |
|---|---|
| **Cloning** | Generally refers to creating a copy of a repository on your local machine. Cloned copies can be kept **in sync** between the two locations. |
| **Forking** | Allows you to modify or extend a project **without affecting the original project**. Frequently used to take an existing project and make it the starting point for your new project. |

## Cloning a GitHub Repository

1. Navigate to the repository that you want to clone.
2. Under the repository name, click **Code**.
3. In the **Clone with HTTPS** section, click the **Clipboard** button to copy the URL.
   - To download the source code, you can click **Download Zip**, but this does not include version control information.
4. On your local machine, open a terminal window and change to the directory where you want the clone to be copied.
5. Type `git clone`, followed by pasting the URL that you copied above, and then press **Enter** to execute the cloning.

### Syncing Changes Back to GitHub

| Step | Command | Description |
|---|---|---|
| 1 | `git add <files>` | Moves the changed files into a **staging area** on your local repository. The staging area is where commits can be formatted and reviewed before completing the commit. |
| 2 | `git commit -m "message"` | Commits the changes in the staging area. |
| 3 | `git push` | Pushes all the committed changes into the repository. |

## Remote Repositories

- **Remote repositories** are repositories that are stored elsewhere — on the internet, on your network, even on your local computer.
- You can have several remote repositories, each of which generally is either **read-only** or **read-write** for you.
- Collaborating with others involves managing these remote repositories and involves **push, pull, and fetch** operations to and from them when you need to share work.

| Command | Description |
|---|---|
| `git push` | Transfers your changes to the remote repo. |
| `git fetch` | Transfers any changes from the remote repo to your local repo. It does **not** merge those changes to the branch you are working on — you can perform a merge manually if you want. |
| `git pull` | Transfers any changes from the remote repo to your local repo **and merges** them to a branch. |

> **Note:** Users use the terms **upstream** and **origin** when talking about remote repos. Origin generally refers to **your fork**, and upstream refers to the **original work**. These are the norms — you can of course name them anything you like.

## Forking

- Forking is used to take a copy of a GitHub repository and use it as the **base for a new project**.
- You can also use forking to **submit back changes** into the original repository, or to independently make changes to a project.
- When you are satisfied with your changes, submit a **pull request** to the original project owner — they can decide whether or not to accept your changes.
- It is often a **legal requirement** to keep a copy of the license file — even if no legal requirement exists, it's good practice.

### How to Fork a Repository

1. Navigate to the repository that you want to fork.
2. In the top right corner, click the **Fork** button.

### Keeping a Fork in Sync

To keep a fork in sync with the original work from a local clone:

1. Create a **local clone** of the project.
2. Open a terminal and change to the directory containing the clone.
3. Type `git remote -v` — this gives you the remote repository.
4. Type `git remote add upstream` with the pasted-in directory that you used in creating your clone.
   - Adding **upstream** adds the original repository as a new remote repository labeled **upstream**.
   - If you type `git remote -v` again, you'll see the change reflected.

| Command | Description |
|---|---|
| `git fetch upstream` | Grabs upstream branches. |
| `git merge upstream/main` | Merges changes into the main branch. |
| `git pull upstream` | Fetches and merges the remote branch in the same step. Reduces the number of steps to sync with a remote branch, but the automatic merges are not always desired. |

## Recap

- GitHub has over **100 million** existing repositories that you can use.
- You can **clone** a repository to copy it to your local machine and sync changes back to the original repository.
- You can **fork** a repository to use it as the base for a new project or to work on a project independently.

---

# 5. Cloning versus Forking

## Introduction

- GitHub allows multiple developers to **collaborate** on their code base in parallel.
- A project in GitHub.com resides either as a **public** or **private repository**.
- Each developer working on that project may have their own copy of the repository on their computer, which they refer to as their **local repo**, and one that is on GitHub.com, which they refer to as the **remote repo**.

## Forking

### Scenario

- Let's say you have an existing project named **Grand Messaging**, and you are looking to create a new or derivative project, **Grand Messaging Plus**, which offers additional features and improvements over the original.
- There's no need to start creating your code base again — you can simply **fork** the existing Grand Messaging project, create Grand Messaging Plus, and develop on top of the existing code base.

### How to Fork

- To fork a public project, go to its **GitHub project page** and select **Fork** at the top of the page.
- This fork option is available **only while using the web interface** — there is no native git command to create a fork.

### Key Terms

| Term | Description |
|---|---|
| **Upstream repository** | The repo from which you create the fork — referred to as the **original upstream repository**. |
| **Origin** | Once you fork the original upstream, the forked copy of the repo becomes the **origin**. Developers with access to the origin can create clones of it on their local machines. |

- After cloning, you can create **branches** and easily make changes to the code base, like adding features, enhancements, or fixing bugs.
- Finally, you can **add, commit, and push** your changes to the branch and **request to merge** the branch with the main branch in the origin.

> **Note:** Synchronization of changes using **push and merge** can only be done with repos that the developers have right access to.

### Contributing Back via Pull Request

- What if you want to contribute your changes back to the original upstream that you do **not** have right access to?
- You can submit a **pull request** for your proposed changes by selecting **New pull request** from the **Pull requests** tab.
- The maintainers of the upstream project can review the changes in the pull request, provide feedback, and **merge accordingly** — unless there are any conflicts to be resolved.

### Creating Branches and Synchronizing Changes

| Step | Command | Description |
|---|---|---|
| 1 | `git branch` | Create a branch. |
| 2 | `git checkout` | Make the branch active. |
| 3 | `git add` + `git commit` | Save and stage the changes. |
| 4 | (set up upstream branch, then push) | Set up an upstream branch for the newly created branch and push the changes to the new branch. |
| 5 | (raise request) | Raise a request to the maintainer to merge the changes in the new branch into the main branch after reviewing it. |

### Forking Workflow Recap

1. Create a **fork** of an upstream project — it becomes the **origin**.
2. The developer creates **clones** on local machines, makes changes.
3. Use `git push` to push the updated main branch back to the origin by creating **pull requests**.
4. The upstream project maintainers **review** the changes and then **merge** if there are no conflicts.

> **Note:** `git merge` lets you take independent lines of development in git branches and integrate them into a single branch.

## Cloning

### Scenario

- Let's say a new developer joins your project to upgrade **Grand Messaging** to **Grand Messaging Plus**.
- How are you going to share the remote repo with the new developer to collaborate on the project? This is where **cloning** comes in.

### How to Clone

- You can clone any public repo in GitHub, or a private repo that you have access to, by going to that repo and selecting the **Code** button.
- GitHub gives you the ability to copy the **HTTPS URL** and then execute the `git clone <URL>` command from your local machine.
- After cloning, you can follow the same process of updating your code base and merging with the main branch.

### Cloning Workflow

1. Cloning comes into the picture once you have **forked** your repo and it has now become the **origin**.
2. Use the origin to create an **identical copy** of the remote repo using the `git clone` command, which the developer can use on their computer.
3. The new developer creates a **new branch**, makes changes, and saves them using **add** and **commit** operations.
4. They **push** the new branch to the origin to get their changes reviewed.
5. A reviewer or maintainer uses `git fetch` or `git pull` to get the latest copy of the repo, and `git diff` to help identify and compare the changes in the branch.
6. Once reviewed, they can use `git checkout` and **merge** the branch into main.
7. Lastly, anyone with maintainer access can create a **pull request** to the original upstream to initiate the changes in the original repo.

<p align="left">
  <img src="../../Images/clone_workflow.jpg" width="750">
</p>

## Recap

- If you want to create a **derivative project** from another project as the starting point, you can choose to **fork** a project. The repo that you fork from is referred to as the **upstream repo**.
- To contribute your changes back to the upstream project for which you do not have right access, you can submit a **pull request (PR)**. The maintainers of the upstream project can review the changes, provide feedback, and merge accordingly unless there are conflicts to be resolved.
- You can create an identical copy of the remote repo using the `git clone` operation. The remote repo from which the project is cloned is also referred to as the **origin**.
- To create branches and synchronize changes, the git commands used are:
  - `git branch` — to create a branch
  - `git checkout` — to activate the branch
  - `git add` and `git commit` — to save changes
  - `git push` — to push the branch to the remote repo
  - `git merge` — to merge the changes to the main branch

---

# 6. Managing GitHub Projects

## Introduction

- GitHub is a popular platform for **version control and project management**.
- Managing your GitHub projects is required for **effective collaboration** and **project organization**.
- Multiple roles are involved in managing a project:
  - **Developer**
  - **Integrator**
  - **Repository Administrator**
- When working with Git, you can use **Git commands** or **desktop tools** such as **GitHub Desktop**.

## Github Developer

- A developer working as a **participant** in a group project needs to learn how to communicate with others and use certain commands, in addition to the ones needed by a **standalone developer**.

| Command | Description |
|---|---|
| `git clone` | Used to create a copy from **upstream** — a remote shared repository that the developer wants to work on. |
| `git pull` / `git fetch` | Used to pull or fetch the repository from **origin** to keep up to date with the upstream. |
| `git push` | Used to push commits to the shared repository, if you adopt a **concurrent versioning system** for the repository workflow. |
| `git request-pull` | Creates a **summary of changes** for your upstream to pull. |

## Github Integrator

- An integrator in a group project:
  - **Receives changes** made by others.
  - **Reviews and integrates** them.
  - **Responds to pull requests**.
  - **Publishes the result** for others to use.
- Integrators use the following commands in addition to the ones needed by participants:

| Command | Description |
|---|---|
| `git pull` | Helps you **merge** with your trusted lieutenants. |
| `git revert` | Will **undo** any botched commits. |
| `git push` | Helps to **publish** the project from the local repo to the remote repo. |

## Github Repository Administrator

- The repository administrator **structures how the repository is organized** and how users interact with the repository.
- They also manage **communities, asset types, relationships, categories, and attributes**.
- A repository administrator **sets up and maintains access** to the repository for developers.
- They also:
  - **Configure the servers** needed for accessing the web services and documentation.
  - **Define email and index settings**.
  - **Manage the look and feel** of the application.
- Repository admins can use **GitHub Actions** to automate software workflows, including **Continuous Integration and Continuous Delivery (CI/CD)**.

## Recap

- Multiple roles are involved in managing a project: **developer, integrator, and repository administrator**.
- Each role uses different Git commands to communicate with collaborators.
- A **developer** working in a group project uses commands like `git clone`, `git pull`, `git fetch`, `git push`, and `git request-pull`, in addition to the ones needed by a standalone developer.
- An **integrator** in a group project reviews and integrates changes made by others. Integrators use commands like `git pull`, `git revert`, and `git push`, in addition to the ones needed by participants.
- The **repository administrator** structures how the repository is organized and how users interact with the repository. They also configure the servers needed for accessing the web services and documentation, define email and index settings, and manage the look and feel of the application.

---

