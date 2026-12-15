# INTERNSHIP DAILY REPORT

## DAY 7 – GIT MERGING AND CONFLICT RESOLUTION 
**Student ID:** STU-00043

## 1. Objective

The objective of this session was to understand Git merging techniques, combine changes from different branches, and learn how to identify and resolve merge conflicts. The practical session focused on fast-forward merging, non-fast-forward merging, and handling conflicts when multiple branches modify the same file.

## 2. Topics Covered

### 1. Introduction to Git Merging

Learned how Git combines changes from different branches into a single branch. Understood the importance of merging when working on projects with multiple branches.

### 2. Fast-Forward Merge

Understood how Git moves the current branch pointer forward when the target branch has no separate commits. Practised merging the feature-about branch into the main branch.

### 3. Non-Fast-Forward Merge

Learned how Git combines changes from branches that have independent commits. Practised merging the feature-contact branch into main and observed the creation of a merge commit.

### 4. Merge Commit Verification

Learned how to inspect merge commits and their parent commits using Git commands. Also understood how to identify the common ancestor of two branches.

### 5. Deleting Merged Branches

Learned how to delete feature branches after successfully merging them. Used Git branch commands to check the available branches.

### 6. Understanding Merge Conflicts

Understood why merge conflicts occur when different branches modify the same line of a file. Practised creating a conflict by making different changes in two branches.

### 7. Manual Conflict Resolution

Learned how to identify Git conflict markers in a file. Resolved the conflict manually by editing the file, staging the changes, and creating a commit.

### 8. Git History Verification

Used Git log commands to view the commit history and branch structure. Verified the final merge and checked the repository status.

## 3. Practical Screenshots

### Screenshot 1 – Repository Verification and Initial Commit History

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

<img width="700" alt="Screenshot 1" src="https://github.com/user-attachments/assets/7b71af4e-4a71-403a-8935-d501492d2951" />

---

### Screenshot 2 – Creating and Committing the Contact Page

**Step 1: Switching to the Feature Branch**

The `git switch` command was used to move to the feature-contact branch to add a new contact page.

```bash
git switch feature-contact
```

**Step 2: Creating the Contact HTML File**

The `echo` command was used to create a new HTML file named contact.html and add the page content.

```bash
echo "<h1>Contact Us</h1>" > contact.html
echo "<p>GIR Internship. Day-07, Git Merging.</p>" >> contact.html
```

**Step 3: Viewing the File Content**

The `cat` command was used to verify the content added to the contact.html file.

```bash
cat contact.html
```

**Step 4: Staging and Committing Changes**

The file was added to the staging area and committed with a suitable commit message.

```bash
git add contact.html
git commit -m "Add contact page"
```

<img width="700" alt="Screenshot 2" src="https://github.com/user-attachments/assets/caf25657-be4d-459b-9f44-64e96a6ac46c" />

---

### Screenshot 3 – Performing Fast-Forward Merge

**Step 1: Switching to the Main Branch**

The following command was used to switch from the feature branch to the main branch.

```bash
git switch main
```

**Step 2: Performing Fast-Forward Merge**

The feature-about branch was merged into the main branch. Git performed a fast-forward merge by moving the main branch pointer forward.

```bash
git merge feature-about
```

**Step 3: Verifying the Merged Files**

The `ls` command was used to check the files available in the main branch.

```bash
ls
```

**Step 4: Checking the About Page Content**

The `cat` command was used to display the content of the about.html file after merging.

```bash
cat about.html
```

<img width="700" alt="Screenshot 3" src="https://github.com/user-attachments/assets/7c65d406-fc01-4d5e-a299-b64a43afc307" />

---

### Screenshot 4 – Performing Non-Fast-Forward Merge

**Step 1: Verifying the Active Branch**

The following command was used to confirm that the current branch was main.

```bash
git branch --show-current
```

**Step 2: Merging the Feature-Contact Branch**

The feature-contact branch was merged into main. Since both branches contained independent commits, Git created a separate merge commit using the ORT strategy.

```bash
git merge feature-contact -m "Merge branch 'feature-contact' into main"
```

**Step 3: Verifying the Merged Files**

The `ls` command was used to verify the presence of the merged files.

```bash
ls
```

**Step 4: Checking the HTML File Contents**

The following commands were used to verify the contents of the merged HTML files.

```bash
cat about.html
cat contact.html
```

<img width="700" alt="Screenshot 4" src="https://github.com/user-attachments/assets/407edfcc-d66f-42ee-a3e6-35e01b6b327b" />

---

### Screenshot 5 – Verifying Merge Commit and Parent History

**Step 1: Viewing the Graphical Commit History**

The following command was used to display the commit history along with branch information and merge relationships.

```bash
git log --oneline --graph --decorate --all
```

**Step 2: Displaying Merge Commit Details**

The command was used to identify the merge commit hash and its parent commit hashes.

```bash
git log -1 --pretty=format:"Merge commit: %h%nParents: %p%n"
```

**Step 3: Identifying the First Parent Commit**

The first parent of the merge commit was displayed using the following command.

```bash
git show --no-patch --oneline HEAD^1
```

**Step 4: Identifying the Second Parent Commit**

The second parent of the merge commit was displayed using the following command.

```bash
git show --no-patch --oneline HEAD^2
```

**Step 5: Finding the Common Ancestor**

The `git merge-base` command was used to identify the common ancestor of the two parent commits.

```bash
git merge-base HEAD^1 HEAD^2
```

<img width="700" alt="Screenshot 5" src="https://github.com/user-attachments/assets/00f3b757-8c7a-41b7-b071-49940055c8e7" />

---

### Screenshot 6 – Deleting Merged Feature Branches

**Step 1: Deleting the Merged Branches**

After successfully merging the feature branches, the following command was used to delete feature-about and feature-contact from the local repository.

```bash
git branch -d feature-about feature-contact
```

**Step 2: Verifying Available Branches**

The `git branch` command was used to verify the remaining branches in the repository.

```bash
git branch
```

Only the main branch remained after deleting the merged feature branches.

<img width="700" alt="Screenshot 6" src="https://github.com/user-attachments/assets/398c2d89-92fb-429a-a5ca-e9d9616fa7b2" />

---

### Screenshot 7 – Creating a Team File and Initial Commit

**Step 1: Creating the Team File**

A new file named team.txt was created on the main branch using the `echo` command. Project details were added to the file.

```bash
echo "Team Project" > team.txt
echo "Project Lead: To be decided" >> team.txt
echo "Status: Planning" >> team.txt
```

**Step 2: Verifying the File Content**

The `cat` command was used to display and verify the content of team.txt.

```bash
cat team.txt
```

**Step 3: Staging the File**

The newly created file was added to the staging area.

```bash
git add team.txt
```

**Step 4: Committing the File**

The file was committed to the repository with the following command.

```bash
git commit -m "Add team file"
```

<img width="700" alt="Screenshot 7" src="https://github.com/user-attachments/assets/3e57db1b-d060-4f77-9306-1e51972f5ead" />

---

### Screenshot 8 – Creating Branch-A and Modifying the Project Lead

**Step 1: Creating Branch-A**

A new branch named branch-A was created to make changes to the team.txt file.

```bash
git switch -c branch-A
```

**Step 2: Modifying the Project Lead**

The `sed` command was used to change the project lead from "To be decided" to "Asha".

```bash
sed -i 's/Project Lead: To be decided/Project Lead: Asha/' team.txt
```

**Step 3: Verifying the Modified File**

The `cat` command was used to verify the updated project lead information.

```bash
cat team.txt
```

**Step 4: Staging and Committing Changes**

The modified file was staged and committed in branch-A.

```bash
git add team.txt
git commit -m "Set project lead to Asha"
```

<img width="700" alt="Screenshot 8" src="https://github.com/user-attachments/assets/b5ef96fd-f0f4-4f3c-9421-01a277eb7096" />

---

### Screenshot 9 – Creating Branch-B and Generating a Merge Conflict

**Step 1: Switching Back to Main**

The following command was used to return to the main branch.

```bash
git switch main
```

**Step 2: Creating Branch-B**

A second branch named branch-B was created to make another modification to team.txt.

```bash
git switch -c branch-B
```

**Step 3: Modifying the Project Lead**

The project lead was changed from "To be decided" to "Ravi" in branch-B.

```bash
sed -i 's/Project Lead: To be decided/Project Lead: Ravi/' team.txt
```

**Step 4: Staging and Committing Branch-B Changes**

The modified file was added to the staging area and committed.

```bash
git add team.txt
git commit -m "Set project lead to Ravi"
```

**Step 5: Merging Branch-A into Branch-B**

The following command was used to merge branch-A into the currently active branch-B. Since both branches modified the same line differently, Git generated a merge conflict.

```bash
git merge branch-A
```

**Step 6: Checking the Merge Conflict**

The `git status` command was used to identify the file containing the merge conflict.

```bash
git status
```

**Step 7: Viewing the Conflicting Content**

The `cat` command was used to display the conflict markers and understand the differences between the two branches.

```bash
cat team.txt
```

<img width="700" alt="Screenshot 9" src="https://github.com/user-attachments/assets/65aebb79-1600-41e7-a2c5-cd387feb026b" />

---

### Screenshot 10 – Resolving the Merge Conflict Manually

**Step 1: Opening the Conflicting File**

The team.txt file was opened using Notepad to resolve the merge conflict manually.

```bash
notepad team.txt
```

**Step 2: Updating the File Content**

The conflicting content was replaced by combining the changes from both branches.

The final content was:

```text
Team Project
Project Lead: Asha and Ravi (co-leads)
Status: Planning
```

**Step 3: Verifying the Resolved File**

The `cat` command was used to verify the updated content of team.txt.

```bash
cat team.txt
```

**Step 4: Checking for Remaining Conflict Markers**

The `grep` command was used to check whether any merge conflict markers remained in the file.

```bash
grep -nE '^(<<<<<<<|=======|>>>>>>>)' team.txt
```

**Step 5: Staging the Resolved File**

The resolved file was added to the staging area.

```bash
git add team.txt
```

**Step 6: Checking Repository Status**

The `git status` command was used to verify that the conflict was resolved and the file was ready to be committed.

```bash
git status
```

**Step 7: Committing the Conflict Resolution**

The resolved changes were committed to complete the merge operation.

```bash
git commit -m "Resolve merge conflict in team.txt"
```

<img width="700" alt="Screenshot 10" src="https://github.com/user-attachments/assets/c426e317-1166-470b-895d-d6681a0ca289" />

---

### Screenshot 11 – Merging the Resolved Branch into Main and Final Verification

**Step 1: Switching to the Main Branch**

After resolving the conflict in branch-B, the following command was used to switch back to main.

```bash
git switch main
```

**Step 2: Merging Branch-B into Main**

The resolved branch-B was merged into main. Git performed a fast-forward merge because main was behind branch-B.

```bash
git merge branch-B
```

**Step 3: Verifying the Final Team File**

The `cat` command was used to verify that the resolved project lead information was available in the main branch.

```bash
cat team.txt
```

**Step 4: Checking the Final Repository Files**

The `ls` command was used to display all the files available in the main branch after merging.

```bash
ls
```

**Step 5: Checking the Final Repository Status**

The `git status` command was used to verify that all changes were committed and the working tree was clean.

```bash
git status
```

**Step 6: Viewing the Final Git Commit History**

Finally, the following command was used to display the complete commit history and verify the branch merging and conflict resolution process.

```bash
git log --oneline --graph --decorate --all
```

<img width="700" alt="Screenshot 11" src="https://github.com/user-attachments/assets/6341a6a0-bbdb-4997-b548-7c19df32ced4" />

---

## 4. Key Learnings

- Learned how to perform fast-forward and non-fast-forward merges to combine changes from different Git branches.
- Understood how Git creates merge commits and how to identify parent commits and common ancestors.
- Gained practical knowledge of creating and managing multiple branches in a Git repository.
- Learned how merge conflicts occur when different branches modify the same line of a file and how to resolve them manually.
- Practised using Git commands to verify commit history, branch information and repository status.

## 5. Outcome

Successfully performed fast-forward and non-fast-forward merges, created and managed multiple branches, and generated and resolved a merge conflict. Finally, merged the resolved changes into the main branch and verified the Git commit history and repository status.
