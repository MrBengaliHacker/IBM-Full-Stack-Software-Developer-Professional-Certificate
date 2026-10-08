# 1. Overview of Git and GitHub

## Introduction to Version Control

### What is a Version Control System?

- A **version control system (VCS)** lets you **track your changes** to source code (or any file) over time.
- This makes it easy to **recover older versions** of your document if you make a mistake.
- It also makes **collaboration with other team members** much easier.

### Example: Shopping List Analogy

<p align="left">
  <img src="../../Images/ShoppingList.png" width="650">
</p>

Imagine you have a shared shopping list and want your roommates to confirm the items you need and add additional ones.

| Scenario | Result |
|---|---|
| **Without version control** | Everyone edits the list independently, a mess to clean up before you can go shopping. |
| **With version control** | Everyone's contributions are tracked and combined, you know exactly what you need. |

> **Note:** Version control is widely used for code, but it can also be applied to images, documents, and many other file types.

## What is Git?

- Git is **free and open-source software**, distributed under the **General Public License (GNU)**.
- Git is a **Distributed Version Control System (DVCS)**.

### Key Characteristics of Git

| Feature | Description |
|---|---|
| **Distributed** | Users anywhere in the world can hold a full copy of a project on their own computer. |
| **Sync** | After making local changes, users can sync their version to a remote server to share it with others. |
| **Popularity** | The distributed aspect is one of the main reasons Git has become one of the most popular version control systems. |
| **Branching strategies** | Git supports strategies such as **feature branching** to organize and manage development. |
| **Interface** | Git can be used entirely through the **command line interface (CLI)**, without needing a web interface. |

## What is GitHub?

- **GitHub** is one of the most popular **web-hosted services** for Git repositories.
- You can use Git without a web interface using the **command line interface**.

### Other Git Repository Services
- **GitLab**
- **Bitbucket**
- **Beanstalk**

## Key Terms and Definitions

Before working with Git and GitHub, it helps to know the following basic terms:

| Term | Description |
|---|---|
| **SSH (Secure Shell)** | A method for **secure remote login** from one computer to another. |
| **Repository (Repo)** | Contains your **project folders** that are set up for version control. |
| **Fork** | A **copy of a repository**. |
| **Pull Request (PR)** | A request for someone to **review and approve** your changes before they become final. |
| **Working Directory** | The files and subdirectories on your computer that are **associated with a Git repository**. |
| **Commit** | A **snapshot** of the project's current state at a specific point in time, along with a description of the changes made. |
| **Branch** | A **separate line of development** that allows you to work on features or fixes independently. |
| **Merge** | Combines changes from one branch into another — typically merging a **feature branch into the main branch**. |
| **Clone** | Creates a **local copy** of a remote Git repository on your computer. |

---

# 2. Introduction to GitHub

## Background: Origins of Git

- Linux development in the early 2000s was managed under a free-to-use system known as **BitKeeper**.
- In 2005, BitKeeper changed to a **for-fee system**, which was problematic for Linux developers for many reasons.
- **Linus Torvalds** led a team to develop a replacement source-version control system.
- The project ran in a short timeframe, and its key characteristics were defined by a small group.

### Key Design Characteristics

| Characteristic | Description |
|---|---|
| **Strong support for non-linear development** | Linux patches were then arriving at a rate of 6.7 patches per second. |
| **Distributed development** | Each developer can have a local copy of the full development history. |
| **Compatibility with existing systems and protocols** | Necessary to acknowledge the diversity of the Linux community. |
| **Efficient handling of large projects** | — |
| **Cryptographic authentication of history** | Makes certain that distributed systems all have identical code updates. |
| **Pluggable merge strategies** | Many pathways of development can lead to complex integration decisions that might require explicit integration strategies. |

## What is Special About the Git Repository Model?

- Git is designed as a **distributed version-control system**.
- Primarily focused on **tracking source code** during development.
- Contains elements to **coordinate among programmers**, **track changes**, and **support non-linear workflows**.
- Created in **2005** by **Linus Torvalds** for distribution of Linux kernels.
- Git is a distributed version-control system that is used to **track changes to content**.
- It serves as a **central point for collaboration**, with a particular focus on **agile development methodologies**.

### Central vs. Distributed Version Control

| Model | Description |
|---|---|
| **Central version control system** | Every developer needs to **check out** code from the central system and **commit back** into it. |
| **Git (distributed)** | Each developer has a **local copy** of the full development history, and changes are copied from one repository to another. **Each developer can act as a hub.** |

- When Git is used correctly, there is a **main branch** that corresponds to the **deployable code**.
- Teams can **continuously integrate** changes that are ready to be released, and can simultaneously **work on separate branches** in between releases.
- Git also allows **centralized administration of tasks** with **access-level controls** for each team.
- Git can co-exist **locally**, such as through the **GitHub Desktop client**, or it can be used directly through a **browser** connected to the **GitHub web interface**.

> **Note:** IBM Cloud is based on sound and established open-source tools, including Git repositories — often called **repos**.

## What is GitHub?

- **GitHub** is an **online hosting service** for Git repositories.
- GitHub is hosted by a **subsidiary of Microsoft**.
- GitHub offers **free, professional, and enterprise accounts**.
- As of **August 2019**, GitHub had over **100M repositories**.

### What is a Repository?

- A **data structure** for storing documents, including **application source code**.
- A repository can **track and maintain version control**.

## What is GitLab?

- **GitLab** is a **complete DevOps platform**, delivered as a **single application**.
- GitLab provides access to **Git repositories**, controlled by **source code management**.

### With GitLab, Developers Can:

- **Collaborate** — reviewing code, making comments, and helping to improve each other's code.
- Work from their **own local copy** of the code.
- **Branch and merge** code when required.
- **Streamline testing and delivery** with built-in **Continuous Integration (CI)** and **Continuous Delivery (CD)**.

---

# 3. GitHub Repositories

## Signing Up for a GitHub Account

- Signing up for a **free, personal account** on GitHub is quick and easy.
- Start at the GitHub site: **https://github.com**
- You'll need to:
  1. Choose a **username**.
  2. Enter your **email address**.
  3. Select a **password**.
  4. Click **Sign up for GitHub**.
- Next, you'll have a short test to prove that you're a person — click **Verify** and solve the puzzle presented.
- When done, click **Join a free plan**, then you'll be taken to a screen to select the **type of account** — most likely a **free, personal account** is all that you'll want.
- Choose to set up a **personal, free account**, which is the default.
- GitHub asks some questions about your **work, programming experience, and interests** — you can **skip these** if you want.
- Finally, you'll have to respond to an **email** you receive, which proves you linked to GitHub from an account that you access.

## Getting Started After Sign-Up

GitHub provides you with some starting points. You can choose to:

- **Create a repository**, or
- **Create an organization**, or
- Take the **Introduction to GitHub** course, or
- **Skip this for now** and get straight to work.

| Term | Description |
|---|---|
| **Repository** | A data structure for storing documents, including application source code, which tracks and maintains version control. |
| **Organization** | A collection of user accounts that owns repositories. |

> **Note:** Organizations have one or more **owners**, who have **administrative privileges** for the organization.

- GitHub provides many resources to help you work effectively — when you have time, read the **GitHub Guide**.

## The Repository

- The **heart of a Git-based project** is the repository.
- It contains all your code and related artifacts, including things like:
  - A **README file** to describe the purpose of the project.
  - A **license** to express the ways in which people can use your code.
  - Etc.
- You can make your repository:
  - **Private** — only available to people with accounts that have permission to see it.
  - **Public** — searchable and seen by everyone.

## Repository Tabs

<p align="left">
  <img src="../../Images/repo.png" width="950">
</p>

When you create your repository, it has a number of tabs, and is opened to the **Code** tab.

| Tab | Description |
|---|---|
| **Code** | Where all the source files reside. Git was initially created as a source code repository, and now all sorts of files end up here. If you created a README and/or license, that's all that's here right now. |
| **Issues** | Lets you track and plan using tools such as "Issues," which lists all open items against your project base. |
| **Pull Requests** | Part of the mechanism for collaborating with other users. Pull requests define changes that are committed and ready for review before being merged into the main branch. |
| **Projects** | All the tools for managing, sorting, and planning your various projects — the core of the collaborative power of GitHub. |
| **Wiki, Security, and Insights** | Often left for more advanced users; these tools provide a communication base to the external user community. |
| **Settings** | Allows for a lot of personalization, including changing the name of your repository and controlling access. |

---

# 4. GitHub - Getting Started

## Prerequisite

- Before continuing with this video, **register for a GitHub account** and **log in**.

## Creating a New Repository

<p align="left">
  <img src="../../Images/newrepo.png" width="750">
</p>

- Click **+**, then click **New Repository**.
- To create a new repository, you need to provide these details:
  - Give your new repository a **name**.
  - Optionally, add a **description** of your repository.
  - Choose the **repository visibility** — whether you want it to be **public** or **private**.
  - Choose the option to **Initialize this repository with README file**.
- Then click **Create Repository**.
- You will now be redirected to the repository you have created.
- The **root folder** of your repository is listed by default, and it has just one file: **ReadMe.md**.

## Editing the README

<p align="left">
  <img src="../../Images/commit.png" width="850">
</p>

- You can edit the README in your browser — click the **pencil icon** to open the **online editor**, and you can change the text of the README.
- To save your changes to the repository, you must **commit** them.
- After making your changes, scroll down to the **Commit changes** section.
- Add a **commit message** and optionally add a **description**, then click **Commit changes**.

> **Note:** "Commit changes" is used to **save your changes** to the repository.

- Go back to the home screen by clicking the **repository name link**.
- Note that the readme file is updated, and verify your changes.

<p align="left">
  <img src="../../Images/updated_readme.png" width="550">
</p>

## Creating a New File

<p align="left">
  <img src="../../Images/create_file.png" width="750">
</p>
<p align="left">
  <img src="../../Images/python_file.png" width="750">
</p>
Using the **built-in web editor** provided by GitHub, which runs in the browser:

- Click **Add File**, then click **Create New File** to create the new file.
- Example: to create a Python file called **firstpython.py**:
  1. First, provide the **file name**.
  2. Next, add a **comment** that describes your code.
  3. Then add the **code**.
  4. Once finished, **commit the change** to the repository.
- You can see that your file is now added to the repository, and the repository listing shows **when the file was added or changed**.

<p align="left">
  <img src="../../Images/new_python_file.png" width="750">
</p>

## Editing an Existing File

- Click the **file name**, then click the **pencil icon**.
- Make your edits and **commit the changes**.

## Uploading a File from Your Local System

<p align="left">
  <img src="../../Images/local_file.png" width="750">
</p>

- From the **home screen** of the repository, click **Add File** and choose the **Upload files** option.
- Click **Choose Your Files** and select the files you want to upload from your local system.
- The file upload process may take a short time, depending on what you are uploading.
- Once the files finish uploading, click **Commit Changes**.
- The repository now reflects the files that were uploaded.
