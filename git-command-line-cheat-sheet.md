## Initialise the current directory as a git repo
git init
git status //check what has been changed
git add . //add the files you want to commit later - "." means add everything
git commit -m "initial commit" //commit all the files added to your local branch with message "initial commit"
git remote add origin https://loksa@bitbucket.org/loksa/anonymisation.git //link the repo you created on bitbucket to your local repo
git push -u origin master push everything you have committed to your local branch (master at this point) to your remote origin (ie: the bitbucket)
git checkout -b dev //checkout your master and create a new branch dev, both on your remotely and locally
git pull //pull the files to your local dev branch
git push //push all your commit from your local branch to the remote branch (dev in this case)
git push --set-upstream origin dev

	• Merging dev with master in done on the bitbucket UI. Summit a pull request and compare, resolve conflict if any (if working with others and changes were made at the same place inconsistently, there will be a conflict)

Create a back-up by creating a release/n.n  using the bitbucket UI (so this is not copied to your local workspace/branch)