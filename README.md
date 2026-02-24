# GitPractice

This repository is for practicing Basic Git and GitHub commands. 

# Introduction to Git
Git is an **open source version control system (VCS)** that allows you to track changes to your codebase over time. 

**Git is fast and distributed**: every developer has the full history of their code repository locally.

Git is **easy to learn** and has an **excellent support for branching, merging and rewriting repository history.**
Pull request allows teams collaboration on Git branches and review each other’s code.

Git captures data like a series of snapshots of a project over time where every snapshot is called a **commit**.
A commit can happen only when changes are staged within the file system or project directory.

## Sections of a Git project:

1. **Working Directory:** The directory where we are currently working.
2. **Staging Area:** The directory where we are staging our changes. Technical name is **Index**; ".git/index" contains the paths and ".git/objects" contains the actual data in a binary format.
3. **Repository:** The directory where we are storing our changes.".git" is the most important directory.

![Git Project](./images/localgit.png)

## Install Git
Download and install Git from [Git Download](https://git-scm.com/downloads/).

## Configure Git
Configure Git with your name and email which will be associated with your commits.
- `git config --global user.name "Your name"`
- `git config --global user.email "youremail@gmail.com"`

Check full configuration:
`git config --list`

### Initialize a new repository/repo in an Existing Directory

`git init`

.git is the hidden directory and can be seen by using `ls -la` command.

### Clone an Existing Repository

- `git clone <YOUR_GITHUB_REPO_URL>`
- `git clone https://github.com/jbhuang0604/awesome-computer-vision.git`

![Clone Existing Repository](./images/CloneRepo.png)

### Check Changes to Repo using `git status` command

![File Lifecycle](./images/filelifecycle.png)

### Add Changes to Staging Area using `git add`
We use `git add <filename>` to add changes to the staging area.
- `git add README.md` #Add only README.md
- `git add file1.txt file2.txt` #Add multiple files
- `git add .` #Add all files in the current directory
- `git add -A` #Add all files in the current directory and subdirectories

### Commit Changes to Repository using `git commit`
- `git commit -m "Your commit message"`
- `git commit -m "Add README.md"`

### View commit history using `git log`
- `git log --stat` show summary of logs


## Single user GitHub
A single user manged repo primarily need the following 3 commands:
- **git add .**   → Git add dot (.) with add all the changes of the current working directory into staging index/area which will go into next commit.
- **git commit -m “Add your commit message”**  → This will complete the commit and Git will take snapshot of the changes.
- **git push** → Git push will send all the changes into your GitHub repository. 

![singleusercommands](./images/singleusercommands.png)

If you are pushing changes for the first time, you will require to connect your local repository with GitHub repository.
![GitandGitHubConnection](./images/GitandGitHubConnection.png)

 We use `git pull` to pull changes from GitHub repository to local repository.




### Git Branching & Merging
- To create a new branch:
`git branch <branchname>`
- To switch to a branch:
`git checkout <branchname>`
- To merge a branch:    
`git merge <branchname>`
- To delete a branch:
`git branch -d <branchname>`

![GitBranching](./images/gitbranch.png)