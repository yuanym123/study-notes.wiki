### 创建仓库
克隆已有仓库：git clone ssh://user@domain.com/repo.git <br>
创建新的本地仓库：git init
### 本地修改
查看工作目录中文件修改状态：git status <br>
查看文件修改细节：git diff <br>
将所有更改添加到下一次提交：git add * <br>
将file的更改添加到下一次提交：git add -p \<file\> <br>
将追踪的文件中所有更改提交：git commit -a <br>
提交之前阶段的修改：git commit <br>
更改最后一次提交：git commit --amend
### 提交历史
显示所有的提交，从最新的开始：git log <br>
显示file的修改时间线：git log -p \<file\> <br>
显示file的修改人、修改时间、修改内容：git blame \<file\>
### 分支branch与标签tag
显示当前存在所有分支：git branch -av <br>
切换HEAD分支：git checkout \<branch\> <br>
基于当前HEAD分支创建新分支：git branch \<new-branch\> <br>
基于远程分支创建新的追踪分支：git checkout --track \<remote/branch\> <br>
删除本地分支：git branch -d \<branch\> <br>
给当前提交打标签：git tag \<tag-name\>
### 更新update与发布publish
列举当前远程配置：git remote -v <br>
显示远程信息：git remote show \<remote\> <br>
添加远程仓库remote：git remote add \<shortname\> \<url\> <br>
下载远程所有更改，而不添加到HEAD：git fetch \<remote\> <br>
下载更改并合并到HEAD：git pull \<remote\> \<branch\> <br>
本地修改发布到远程：git push \<remote\> \<branch\> <br>
删除远程分支：git branch -dr \<remote/branch\> <br>
发布标签：git push --tags
### 合并merge和rebase
合并分支到HEAD：git merge \<branch\> <br>
把HEAD指向指定分支：git rebase \<branch\> <br>
放弃合并：git rebase --abort <br>
解决冲突后设置rebase：git rebase --continue <br>
使用配置的合并工具解决冲突：git mergetool <br>
使用编辑器手动解决冲突，并(在解析后)将文件标记为已解析：git add <resolved-file>，git rm <resolved-file>
### 撤销
放弃工作目录中的所有本地更改：git reset --hard HEAD <br>
丢弃特定文件中的本地更改：git checkout HEAD \<file\> <br>
恢复一个提交(通过产生一个带有相反更改的新提交)：git revert \<commit\> <br>
将HEAD重设为上一次提交，并放弃此后的所有更改：git reset --hard \<commit\> <br>
并将所有更改保存为非阶段化更改：git reset \<commit\> <br>
并保留未提交的本地更改：git reset --keep <commit>

参考链接：https://gitee.com/liaoxuefeng/learn-java/raw/master/teach/git-cheatsheet.pdf