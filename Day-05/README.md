# INTERNSHIP DAILY REPORT

## DAY 5 – GIT AND GITHUB VERSION CONTROL 
**Student ID: STU-00043**

## 1. Objective

To understand Git version control and learn how to manage project files using Git and GitHub. To perform practical operations such as creating a project folder, initializing a Git repository, adding files to the staging area, committing changes, connecting a local repository to GitHub, and pushing files to a remote repository.

## 2. Topics Covered

### Git Workflow – Four Stages

<img width="700" alt="Git workflow – four stages" src="https://github.com/user-attachments/assets/3716be5f-4571-417b-b199-ade7f0b1efcd" />

Git follows a four-stage workflow to manage and track changes made to project files. Each stage performs a specific role in the process of saving and sharing code.

### 1. Working Directory

The working directory is where project files are created, modified and deleted. All changes are initially made in this area.

### 2. Staging Area

The staging area contains the selected files or changes that are prepared for the next commit. The `git add` command is used to move changes from the working directory to the staging area.

### 3. Local Repository

The local repository stores the committed changes on the user's computer. The `git commit` command saves the staged changes permanently in the local Git repository.

### 4. Remote Repository

The remote repository stores the project files online using platforms such as GitHub. The `git push` command uploads committed changes from the local repository to the remote repository.

### Git Commands

| S.No | Command | Description |
|---:|---|---|
| 1 | `git init` | Initializes a new Git repository. |
| 2 | `git status` | Displays the current status of the working directory. |
| 3 | `git add index.html` | Adds the specified file to the staging area. |
| 4 | `git add .` | Adds all modified and untracked files to the staging area. |
| 5 | `git commit -m "message"` | Saves staged changes in the local repository. |
| 6 | `git log` | Displays the commit history. |
| 7 | `git log --oneline` | Displays commit history in a short format. |
| 8 | `git remote -v` | Displays the configured remote repository URLs. |
| 9 | `git remote add origin URL` | Connects the local repository to a remote repository. |
| 10 | `git push` | Uploads committed changes to the remote repository. |
| 11 | `git push -u origin main` | Pushes changes and sets the upstream branch. |
| 12 | `git pull` | Fetches and integrates changes from a remote repository. |
| 13 | `git clone URL` | Copies a remote repository to the local system. |
| 14 | `git branch` | Displays the available branches. |
| 15 | `git checkout branch-name` | Switches to another branch. |
| 16 | `git diff` | Displays changes made to files. |
| 17 | `git rm filename` | Removes a tracked file from the repository. |
| 18 | `git show` | Displays information about a commit. |
| 19 | `git fetch` | Downloads updates from a remote repository. |
| 20 | `git config --list` | Displays the configured Git settings. |

## 3. Practical Screenshots

### Screenshot 1 – Creating a New Project Folder Named Day-04-Git-Practice

<img width="600" alt="Screenshot 1" src="https://github.com/user-attachments/assets/9d238b47-5dfb-48ef-ade0-bb5334fc9e00" />

### Screenshot 2 – Opening the Day-04-Git-Practice Folder in Visual Studio Code

<img width="600" alt="Screenshot 2" src="https://github.com/user-attachments/assets/aab3015d-6428-4950-b472-7cac376ba37a" />

### Screenshot 3 – Initializing a Git Repository Using the `git init` Command

<img width="600" alt="Screenshot 3" src="https://github.com/user-attachments/assets/5b32a3b0-9024-4644-b2ae-e93fe6257390" />

### Screenshot 4 – Checking Repository Status Using the `git status` Command

<img width="600" alt="Screenshot 4" src="https://github.com/user-attachments/assets/d4592b82-bea5-4162-8a4f-e9d06b1d51e1" />

### Screenshot 5 – Adding the `index.html` File to the Staging Area Using the `git add` Command

<img width="600" alt="Screenshot 5" src="https://github.com/user-attachments/assets/18800ed7-7d8d-4e02-92bb-911122f561ec" />

### Screenshot 6 – Committing Changes to the Local Repository Using the `git commit` Command

<img width="600" alt="Screenshot 6" src="https://github.com/user-attachments/assets/cebff3f1-f3fe-4695-b2b8-d32b66d99b08" />

### Screenshot 7 – Creating a New GitHub Repository Named Day-04-Git-Practice

<img width="600" alt="Screenshot 7" src="https://github.com/user-attachments/assets/6ce87280-a7d8-40c9-a283-adc887cac05a" />

### Screenshot 8 – Connecting the Local Git Repository to GitHub and Verifying the Remote Repository URL

<img width="600" alt="Screenshot 8" src="https://github.com/user-attachments/assets/da88e3b6-7fe8-4f99-a1c9-8c93e140d28d" />

### Screenshot 9 – Pushing Project Files to GitHub Using the `git push` Command

<img width="600" alt="Screenshot 9" src="https://github.com/user-attachments/assets/5a9c7ab5-edb0-4c0c-890e-296a71b5e0af" />

## 4. Key Learnings

- Understood the importance of Git and GitHub in version control.
- Learned the four stages of Git workflow: Working Directory, Staging Area, Local Repository and Remote Repository.
- Practiced initializing repositories, tracking files and committing changes using Git commands.
- Learned how to connect a local repository to GitHub and push project files.
- Gained practical experience in managing and uploading project files using Git and GitHub.

## 5. Outcome

By the end of Day 4, I gained practical knowledge of Git and GitHub version control. I successfully created a project folder, initialized a Git repository, added files to the staging area, committed changes and connected the local repository to GitHub. I also successfully pushed the project files to the remote repository and learned how Git helps in tracking and managing project changes.

## 6. Practical Repository

[View my Day 4 Git Practical Project](https://github.com/Munnuru-keerthana/Day-04-Git-Practice)
