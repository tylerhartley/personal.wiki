#Git tweaks
[A good cheatsheet](http://cheat.errtheblog.com/s/git)

#### Branching
To clone a remote branch use `git clone -b <branch> <remote_repo>` 

To checkout a remote branch, `git checkout -t origin/branch-name`

To list all remote branches, use `git branch -a`

To delete a local branch: `git branch -d the_local_branch`

To delete a remote branch: `git push origin --delete <branchName>`

To remove tab-completed branches that have been deleted on origin: `git fetch --prune origin`

#### Create and maintain a git submodule
`git submodule add git://github.com/whomsoever/whatever.git` [source](http://stackoverflow.com/questions/5252450/using-someone-elses-repo-as-a-git-submodule-on-github)

Discussion on how to pull updates into a submodule: http://stackoverflow.com/questions/5828324/update-git-submodule

