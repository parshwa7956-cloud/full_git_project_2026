[12:38 pm, 22/04/2026] Parshwa Shah: 1. Configuration Types (HTTPS & SSH Key)
Git connects to remote repositories using two main authentication methods.
HTTPS
Uses username and password / personal access token.
Easy to use for beginners.
Example:
Bash
git clone https://github.com/user/repo.git
SSH Key
Uses public and private key pair.
More secure and no need to enter password every time.
Generate SSH key:
Bash
ssh-keygen -t rsa -b 4096 -C "email@example.com"
2. Git Repository Initialization
Creates a new Git repository in a directory.
Command:
Bash
git init
This creates a hidden .git folder that tracks all version history.
3. Directory / Folder Regarding Commands
Check files:
Bash
ls
Change directory:
Bash
cd foldername
Create directory:
Bash
mkdir foldername
Remove directory:
Bash
rmdir foldername
4. Cloning Process
Copies an existing remote repository to your local system.
Command:
Bash
git clone repository_url
Example:
Bash
git clone https://github.com/user/project.git
5. Git Bash & GUI
Git Bash
Command line interface to use Git commands.
GUI (Graphical User Interface)
Tools like:
GitHub Desktop
Sourcetree
GitKraken
These allow Git operations with buttons instead of commands.
6. File Regarding Commands
Create file:
Bash
touch filename.txt
Check file status:
Bash
git status
Add file to staging area:
Bash
git add filename
Add all files:
Bash
git add .
Commit file:
Bash
git commit -m "message"
7. Basic Commands (Merge & Stash)
Merge
Combines changes from one branch into another.
Bash
git merge branchname
Example:
Bash
git merge feature
Stash
Temporarily saves uncommitted changes.
Bash
git stash
git stash pop
8. Rebase Command
Reapplies commits on top of another branch.
Bash
git rebase branchname
Used to maintain a clean commit history.
9. Revert / Reset
Revert
Creates a new commit that undoes previous commit.
Bash
git revert commit_id
Reset
Moves HEAD to a previous commit.
Bash
git reset --hard commit_id
10. Commit
A commit saves the current state of project files.
Command:
Bash
git commit -m "commit message"
Check commit history:
Bash
git log
11. Branch Regarding Commands
Create branch:
Bash
git branch branchname
Switch branch:
Bash
git checkout branchname
Create + switch branch:
Bash
git checkout -b branchname
Delete branch:
Bash
git branch -d branchname
12. Git Ignore File
.gitignore prevents certain files from being tracked.
Example .gitignore:

node_modules/
*.log
.env
13. Git Pull & Fetch
Fetch
Downloads changes from remote but does not merge.
Bash
git fetch
Pull
Downloads changes and automatically merges.
Bash
git pull
[12:38 pm, 22/04/2026] Zepto: Thank you for Contacting us!
[12:40 pm, 22/04/2026] Parshwa Shah: Command
Use
git init
Initializes a new Git repository in a project folder.
git clone
Copies an existing remote repository to the local machine.
git status
Shows the current state of the repository and tracked/untracked files.
git add
Adds files to the staging area before committing.
git commit
Saves the staged changes to the repository with a message.
git push
Uploads local commits to the remote repository (e.g., GitHub).
git pull
Fetches and merges changes from the remote repository to the local repository.
git fetch
Downloads changes from remote but does not merge them automatically.
git branch
Creates, lists, or deletes branches.
git checkout
Switches between branches.
git merge
Combines changes from one branch into another branch.
git stash
Temporarily s…
[12:40 pm, 22/04/2026] Zepto: Thank you for Contacting us!
[12:41 pm, 22/04/2026] Parshwa Shah: Git init
Git clone
Git add
Git commit
Git push / pull
Git merge
Git stash
Git branch
Git rebase
Git fetch