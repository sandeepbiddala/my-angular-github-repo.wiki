Welcome to the my-angular-github-repo wiki!

Steps to follow to create an Angular App in local and push to the remote repository:
1) Angular app needs to be created with Angular CLI
2) Add the URL of the Remote Repository where the local repository changes will be pushed.
   git remote add origin https://github.com/sandeepbiddala/my-angular-github-repo.git
3) Try to Pull or Push from origin master, we get this error 
   fatal: refusing to merge unrelated histories
4) So do git pull with option that allows unrelated histories
   git pull origin master --allow-unrelated-histories
5) Resolve merge conflict manually and commit if auto merge fails with
   git merge origin origin/master
6) Finally git push - Pushes all the local changes(master) to remote repository(origin/master)
