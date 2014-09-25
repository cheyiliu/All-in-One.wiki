# repo
* ./repo init -u ssh://housy@192.168.7.32:29418/OTT/M3/manifests -b master
* ./repo sync
* ./repo forall -c git stash
* ./repo forall -c git stash clear

# git
### 彻底删除某commit，不保留历史记录
* git reset --hard sha1-commit-id
* git push origin HEAD --force  //need the 'force push' permission
* git reflog / git revert
* http://stackoverflow.com/questions/1338728/delete-commits-from-a-branch-in-git

### git-clean - Remove untracked files from the working tree
* http://git-scm.com/docs/git-clean
* http://stackoverflow.com/questions/61212/how-do-i-remove-local-untracked-files-from-my-current-git-branch

### 修改前一次提交的方法
```
git add .
git commit –amend
```
or
```
git reset HEAD^
#重新修改
git add .
git commit -m “MSG”
```

如果email不对，会无法提交到Gerrit，所以这个命令也可能用到。
```
git commit –amend –author=<user-email>
```

# ref
* http://git-scm.com/book/zh/
* http://git-scm.com/docs