# git command line cheat sheet

### Initialise the current directory as a git repo
`git init`
### Clone a repository from a remote reository
`git clone <Remote repo address>`
### Get git repo status 
`git status `
### Add files in the working directory to the staging area (Index)
* Add all files in the current directory `git add .` 
* Add a specific file in the current directory `git add <File Name>` 
* Add a specific file elsewhere `git add <File Path>` 
### Commit files in the staging area to your local git repository (Head)
`git commit -m "<Put message to describe the changes you made>" `
### Link the local git repo to a remote origin
`git remote add origin <Remote repo address>`
### Push all the files in your local repository to your remote origin branch
`git push  <Remote Name> <Branch Name> ` 
* eg `git push origin <Branch Name>`
* By default, and without additional parameters, `git push` sends all matching branches that have the same names as remote branches.
### Point to a remote origin
`git remote add origin <Remote repo address>`
### Checkout the current remote branch and create a new local feature branch
`git checkout -b feature_x` or to create another layer for all the features:
`git checkout -b feature/US-0001` 
### Switch branch 
`git checkout feature/US-0002` 
### Delete branch
`git branch -d feature/US-0001`
### Pull the latest code from the remote branch that you branched off to your local branch
`git pull`

### To revert to a previous commit, ignoring any changes:
`git reset --hard HEAD`
(HEAD points to your local last commit)
### Drop all your local changes and commits, fetch the latest history from the server and point your local master branch at it 
`git fetch origin`

`git reset --hard origin/master`

### Check you commit comments
`git show`
is the fastest to type, but shows you the diff as well.

`git log -1`
is fast and simple.

`git log -1 --pretty=%B`
if you need just the commit message and nothing else.
### Built-in git GUI
`gitk`



Useful link: http://rogerdudler.github.io/git-guide/