# INTERNSHIP DAILY REPORT
## DAY 6 – GIT BRANCHING AND BRANCH MANAGEMENT

**Student ID:** STU-00043

---

## 1. OBJECTIVE

The objective of Day 6 was to understand Git Branching and learn how to create, manage, and switch between different branches in a Git repository.

The practical session focused on creating feature branches, performing commits independently, switching between branches, and understanding how Git maintains separate development environments for different features.

---

## 2. TOPICS COVERED

1. **Introduction to Git Branching:** Understanding the concept of branching in Git and how it helps developers work on different features independently without affecting the main project.

2. **Understanding Git Repository and Commit History:** Learning how Git maintains a record of project changes through commits and how previous versions can be tracked using commit history.

3. **Viewing Commit History:** Exploring the `git log` command to view detailed commit information, including commit IDs, author details, dates, and commit messages. Also understanding the simplified history using `git log --oneline`.

4. **Branch Creation and Management:** Learning how to create new branches using the `git branch` command and how multiple branches can be maintained within a single repository.

5. **Switching Between Branches:** Practicing the `git switch` command to move between the main branch and feature branches and understanding how the active branch is identified.

6. **Understanding the Main Branch:** Learning the role of the main branch as the primary development branch, which generally contains the stable version of the project.

7. **Feature Branch Development:** Understanding the purpose of feature branches and creating separate branches such as `feature-about` and `feature-contact` to organize individual development tasks.

8. **File Creation and Management in Branches:** Practicing the creation of HTML files inside a feature branch, adding content to the files, and verifying the contents using commands such as `cat` and `ls`.

9. **Working Directory and Repository Status:** Understanding how Git identifies newly created or modified files and checking the current repository status using the `git status` command.

10. **Staging Changes:** Learning the purpose of the staging area and adding newly created files using the `git add` command before committing them.

11. **Committing Changes in Feature Branches:** Practicing the `git commit` command to save changes with meaningful commit messages and understanding how commits are recorded in a particular branch.

12. **Branch Isolation:** Understanding how changes committed in one branch remain separate from another branch until they are merged. This was demonstrated by switching between `main` and `feature-about`.

13. **Branch Verification:** Listing all available branches using `git branch`, identifying the active branch using the asterisk symbol, and verifying successful branch switching.

14. **Repository Navigation Using Linux Commands:** Using basic terminal commands such as `pwd`, `ls`, and `cat` to navigate the working directory, list files, and view file contents.

15. **Understanding Git Branching Workflow:** Learning the basic workflow of creating a branch, switching to it, creating files, staging changes, committing updates, and verifying the changes independently.

---

## 3. PRACTICAL IMPLEMENTATION

### Screenshot 1: Repository Verification and Initial Commit History

**Step 1: Checking the Current Working Directory**

The `pwd` command was used to identify the current working directory where the Git repository was created.

```bash
pwd
```

**Step 2: Checking Repository Status**

The `git status` command was used to check the current status of the repository and verify whether any changes were pending.

```bash
git status
```

**Step 3: Identifying the Active Branch**

The following command was used to identify the currently active branch.

```bash
git branch --show-current
```

**Step 4: Viewing Commit History**

The commit history was displayed using the following command.

```bash
git log --oneline
```

**Screenshot:**

![Screenshot 1 - Repository Verification and Initial Commit History](https://github.com/user-attachments/assets/b33c3c59-f9fc-4113-8446-a2ddc0cbc04b)

---

### Screenshot 2: Viewing Detailed and Simplified Git History

**Step 1: Displaying Detailed Commit History**

The `git log` command was used to view complete information about the commits, including commit IDs, author details, dates, and commit messages.

```bash
git log
```

**Step 2: Displaying Simplified Commit History**

The following command was used to display commits in a shorter and more readable format.

```bash
git log --oneline
```

This command helps to quickly understand the sequence of commits made in the repository.

**Screenshot:**

![Screenshot 2 - Viewing Git Commit History](https://github.com/user-attachments/assets/daf848cd-be1a-4264-9dd9-40594d662105)

---

### Screenshot 3: Creating and Switching to a Feature Branch

**Step 1: Listing Existing Branches**

The following command was used to display the available branches.

```bash
git branch
```

Initially, only the `main` branch was available.

**Step 2: Creating a New Branch**

A new branch named `feature-about` was created using:

```bash
git branch feature-about
```

**Step 3: Verifying the Branches**

The following command was executed to verify the newly created branch.

```bash
git branch
```

**Step 4: Switching to the Feature Branch**

The active branch was changed from `main` to `feature-about`.

```bash
git switch feature-about
```

**Step 5: Checking the Active Branch**

The following command was used to verify the currently active branch.

```bash
git branch
```

The asterisk symbol (*) indicates the active branch.

**Screenshot:**

![Screenshot 3 - Creating and Switching to a Feature Branch](https://github.com/user-attachments/assets/e22a4f20-e2d3-459e-95a8-339cb434af91)

---

### Screenshot 4: Creating and Checking the About HTML File

**Step 1: Creating an HTML File**

After switching to the `feature-about` branch, an HTML file named `about.html` was created.

```bash
echo "<h1>About Us</h1>" > about.html
```

**Step 2: Adding Content to the File**

An additional paragraph was added to the HTML file.

```bash
echo "<p>GIR Internship. Day-06, Git Branching.</p>" >> about.html
```

**Step 3: Viewing File Contents**

The `cat` command was used to display the contents of the newly created file.

```bash
cat about.html
```

**Step 4: Checking Repository Status**

The following command was used to check the status of the repository and identify the newly created file.

```bash
git status
```

**Screenshot:**

![Screenshot 4 - Creating and Checking the About HTML File](https://github.com/user-attachments/assets/66bbb47e-841c-4414-82f7-c2bb91522ecb)

---

### Screenshot 5: Staging, Committing and Verifying Branch Isolation

**Step 1: Adding the File to the Staging Area**

The `git add` command was used to move the newly created file into the staging area.

```bash
git add about.html
```

**Step 2: Committing the Changes**

The changes were saved using the following commit command.

```bash
git commit -m "Add about page"
```

**Step 3: Verifying Commit History**

The updated commit history was checked using:

```bash
git log --oneline
```

**Step 4: Switching to the Main Branch**

The repository was switched back to the main branch.

```bash
git switch main
```

**Step 5: Checking Files in the Main Branch**

The `ls` command was used to list the files available in the main branch.

```bash
ls
```

The `about.html` file was not present in the main branch, demonstrating branch isolation.

**Step 6: Verifying Main Branch History**

The commit history of the main branch was checked using:

```bash
git log --oneline
```

**Step 7: Switching Back to the Feature Branch**

The repository was switched back to the `feature-about` branch.

```bash
git switch feature-about
```

**Step 8: Verifying Feature Branch Files**

The following command was used to list the files available in the feature branch.

```bash
ls
```

The `about.html` file was available in the `feature-about` branch.

**Screenshot:**

![Screenshot 5 - Staging, Committing and Verifying Branch Isolation](https://github.com/user-attachments/assets/a20066fe-e41c-4d6c-a341-dd9243571d61)

---

### Screenshot 6: Creating and Verifying the Contact Feature Branch

**Step 1: Switching to the Main Branch**

Before creating another feature branch, the repository was switched to the main branch.

```bash
git switch main
```

**Step 2: Creating and Switching to a New Branch**

A new branch named `feature-contact` was created, and the repository was switched to it using a single command.

```bash
git switch -c feature-contact
```

**Step 3: Verifying All Available Branches**

The following command was used to list all the branches.

```bash
git branch
```

The output displayed the available branches:

- main
- feature-about
- feature-contact

The asterisk symbol (*) indicates the currently active branch.

**Screenshot:**

![Screenshot 6 - Creating and Verifying the Contact Feature Branch](https://github.com/user-attachments/assets/e00ea7e5-ddef-4ea9-9cad-e2d8e112ccbd)

---

## 4. KEY LEARNINGS

- Understood the concept and importance of Git Branching.
- Learned how to create and switch between different branches.
- Practiced creating files and committing changes in a feature branch.
- Understood how branch isolation keeps changes separate.
- Learned how to verify branches and track commit history using Git commands.

---

## 5. OUTCOME

Successfully understood and practiced Git Branching using a local Git repository. Created and managed multiple branches, performed file creation and commits in the `feature-about` branch, verified branch isolation, and created an additional `feature-contact` branch.

The practical provided a clear understanding of how Git Branching helps organize development work and maintain separate lines of development within a project.
