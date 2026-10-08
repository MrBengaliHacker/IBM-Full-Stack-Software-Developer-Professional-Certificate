# 1. GitHub Branches

## Purpose of Branches

- All files in GitHub are stored on a **branch**.
- The **main branch** is definitive — it stores the **deployable version** of your code.
- The main branch is created by default; however, you can use **any branch** as the main, finished, deployable version of the code.
- When you plan to change things, you **create a new branch** and give it a **descriptive name**.
- The new branch starts as an **exact copy** of the original branch.
- As you make changes, the branch you created **holds the changed code**.

### Creating a New Branch

<p align="left">
  <img src="../../Images/branch.png" width="750">
</p>

- Click the dropdown branch **Main**.
- Add the new branch name into the **new branch text**.
- Select **Create Branch**.

## Branching Workflow

GitHub branches can be very complex for large software projects. For a simple project, consider the following:

1. Start with a **common base** — the initial source for this project.
2. At one point, the code is **branched** while new features are developed.
3. Both branches can be undergoing changes at the same time.
4. When the two streams of work are ready to merge, each branch's code is identified as a **tip**, and the two tips are **merged** into a third, combined branch.

## Committing Changes

- Developers work on source files in a branch.
- Since some projects take a while, the source doesn't make sense right away.
- To change the contents of a file:
  1. Select the file.
  2. Click the **pencil icon**.
  3. Make the changes.
  4. **Commit** the changes.
- When the developer has completed their assigned work, they **commit the code** to save their changes.
- **Commit** indicates that the developer is convinced that the code represents a **stable platform** for the feature or set of features being developed.
- When a developer commits a changed source to their path, they are required to write a **comment** that describes the changes — the comment should be **meaningful and descriptive**.
- The developer can choose to **commit to the current branch** or **create a new branch**.
- Finally, click **Commit changes**.

### Best Practices for Commit Comments

- Don't end the comment message with a **period**.
- Keep commit messages **under 50 characters**.
- Use the **extended window** for the details.
- Always write in an **active voice**.

## Pull Requests

- **Pull** is used to initiate the merging of branches in a way to capture changes.
- A **pull request** makes the proposed committed changes available for **others to review and use**.
- A pull can follow **any commits**, even if the code is unfinished.
- A pull requires a user to **approve** the changes — this can be the author of the change or can be **assigned within the team**.

> **Note:** GitHub automatically makes a pull request on your behalf if you make a change on a branch that you do not own. Since the log files are **immutable**, it is always possible to find the person who approved the merge of the change.

### Opening a Pull Request

1. Click **Pull requests** and select **New pull request**.
2. Select the new branch from the **compare box**.
3. Scroll down to view the changes.
4. Confirm that the changes are what you want to assess.
5. Add a **title** and **description** to the request.
6. Click **Create pull request**.

<p align="left">
  <img src="../../Images/pull_request.png" width="1080">
</p>

## Merging Changes

- The intent of a Git repository is for the **main branch** to be the only deployed code.
- Developers can change source files in a branch, but the changes are **not released** until they are committed.
- A pull command is issued, the code is **reviewed and approved**.
- The approved code is **merged back** into the main code.

### To Merge a Committed Code Change into Main

<p align="left">
  <img src="../../Images/merge.png" width="1080">
</p>

1. Click **Merge pull request**.
2. Click **Confirm merge**.

> **Note:** When all changes for a branch are complete, that branch is considered **obsolete** and should be **deleted**.

---