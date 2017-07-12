# Welcome to the step by step!

## First-Time Git Setup
[Git Setup](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)

## Clone
* `git clone https://github.com/5731074621-PT/newPlaytorium.git`

## Fetch and Update
* `git pull`
* fetch update and merge from branch master `git pull origin master`

## Show
* Show git command `git help`
* Show git command syntax `git <command> -h` ex. `git add -h`
* Show this branch's commit `git show-branch`
  * Show all commit `git show-branch -a`
* Show all branch `git branch -a`
* Show the change `git diff`

## Add
* Check change file: `git status`
* `git add <file>` 
  * Add all file: `git add .`
* `git commit -m '<text>'`
* `git push`

## Create branch
* Show all branch `git branch -a`
* Create branch `git branch <branchname>`
* Change branch: `git checkout <branchname>`
* `git push --set-upstream origin <branchname>`

## Delete branch
* Delete local branch `git branch -d <branchname>`
* Delete remote branch `git push origin :<branchname>`

## Merge
* Update merge branch `git checkout <mergebranch>` `git pull`
* change to base branch `git checkout <basebranch>`
* `git merge <mergebranch>`
* `git push`
* fetch update and merge from master `git pull origin master`

## Reset
* reset add `git reset`
* back to head branch `git reset --hard`