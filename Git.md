#Git tweaks
[A good cheatsheet](http://cheat.errtheblog.com/s/git)

#### Clone a specific git branch
`git clone -b <branch> <remote_repo>` and if you've already cloned a branch and would like to checkout a different branch, `git checkout -t origin/branch-name`

#### Remove a branch
To remove locally: `git branch -d the_local_branch`

To remove remotely: `git push origin --delete <branchName>`

#### Create and maintain a git submodule
`git submodule add git://github.com/whomsoever/whatever.git` [source](http://stackoverflow.com/questions/5252450/using-someone-elses-repo-as-a-git-submodule-on-github)

Discussion on how to pull updates into a submodule: http://stackoverflow.com/questions/5828324/update-git-submodule

