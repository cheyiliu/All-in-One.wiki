### 彻底删除某commit，不保留历史记录
* git reset --hard sha1-commit-id
* git push origin HEAD --force  //need the 'force push' permission
* git reflog / git revert
from http://stackoverflow.com/questions/1338728/delete-commits-from-a-branch-in-git

### git-clean - Remove untracked files from the working tree
ref http://git-scm.com/docs/git-clean
ref http://stackoverflow.com/questions/61212/how-do-i-remove-local-untracked-files-from-my-current-git-branch