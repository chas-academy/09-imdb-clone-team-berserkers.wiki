git fetch
git checkout branch <branchname> - Creates branch locally.
git checkout -b <branchname> - Puts you in the branch of choice.
git pull <remote> <branchname> - Pulls to branch from remote repo. t.ex. git pull origin nav_bar_fix

Feature branch and merging made simple
1) "git pull" - (from master and/or develop branches) Pull master/deploy to make sure you have the latest version
2) "git checkout -b My_Feature" You now have a working branch to do your thing
3) Commit your changes to your local branch
--Changes have occurred in the master/deploy branch-- 
You are now behind (because of the changes to the remote branch) and ahead(your own commits to your feature branch).
4) "git pull" on master/deploy to get the latest changes, your local master/deploy branch is now up to date but your feature branch is still behind/ahead.
5) "git rebase master" / "git rebase develop"  (from your feature branch). Your branch now incorporates the changes that were made to the remote and you are synced.
6) git push and make a pull request against the develop/master branch

