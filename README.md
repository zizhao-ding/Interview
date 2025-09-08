Interview
interview-book

查看远程仓库
git remote -v

如果没有输出，说明没有配置远程仓库。你可以用下面的命令添加远程仓库地址
（请将 <远程仓库地址> 替换为你的实际仓库地址，比如 https://github.com/用户名/仓库名.git）：

git remote add origin <远程仓库地址>
如果已经有关联但想修改地址，可以用：
git remote set-url origin <新的远程仓库地址>


然后再推送代码：
git push origin main (main为仓库分支名字)

需要在第一次推送时为本地分支设置上游（upstream）分支。请执行以下命令：
git push --set-upstream origin main

如果你不确定分支名，可以用 git branch 查看当前分支

本地和远程分支有分叉，Git 需要你指定拉取时的合并策略。你可以选择以下任意一种方式：
方式一：合并（merge，推荐新手使用）
git pull --no-rebase origin main
方式二：变基（rebase，适合想要更干净提交历史）
git pull --rebase origin main
方式三：只允许快进合并（如果不能快进则报错）
git pull --ff-only origin main
一般推荐用第一种（merge），这样不会丢失任何提交。拉取后如果有冲突，解决冲突后再提交并推送：

git add .
git commit -m "解决冲突"
git push origin main

如果你想以后都用某种方式，可以设置全局配置，例如：
git config --global pull.rebase false  （表示以后默认用 merge）

