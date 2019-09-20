Welcome to the git wiki!

git操作流程:
git init：新建一个git库
git status：查看目前状态
git add <文件名>：添加文件从工作区到暂存区
git commit -m “提示信息”：从暂存区提交到代码仓库
git log：查看提交commit的信息
git remote add origin https://github.com/try-git/try_git.git : 添加远程指针
git push -u origin master：将本地的master分支推送到远程origin主机，-u参数表示记住对应关系，下次可以直接git push推送。
git pull origin master：将远程主机origin的代码取回本地，与本地的master分支合并
git diff HEAD：查看与上一次commit的区别
