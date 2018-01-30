常用操作总结

更多的 [Git 命令清单](http://www.ruanyifeng.com/blog/2015/12/git-cheat-sheet.html)

```shell
git init # git 仓库初始化

git add . # 添加整个目录的文件

git status # 查看修改的文件状态

git log # 显示提交的历史

git commit -m "" # 提交

git branch # 显示所有分支

git checkout -b dev # 创建新的分支并切换

git merge dev # 合并到当前分支

git branch -d dev # 删除 dev 分支

git branch -D dev # 强制删除 dev 分支

git clone xxx # 克隆一个版本库

git tag # 列出所有标签

git tag v0.1 # 在当前的 commit 创建标签

git tag -d v0.1 # 删除 tag 标签

git push origin --tags # 推送标签

git push origin master # 提交到远程

git fetch # 拉取远程所有提交

git pull # 拉取远程分支并合并到本地分支

git reset --hard origin/master  # 强制将本地内容指向刚刚同步 git 云端内容

git push origin master --force # 强制覆盖远程 master 分支，即使有冲突

git commit --amend # 修改上一次的提交

git remote -v # 查看远程的链接
```

