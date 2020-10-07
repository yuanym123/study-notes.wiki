## 一、简介
分布式版本控制系统
## 二、版本库
### 1.版本库介绍
版本库又名仓库，英文名repository，仓库内所有文件都被Git管理，每个文件的修改、删除，Git都能跟踪，以便任何时刻都可以追踪历史，或者在将来某个时刻可以“还原”。
### 2.版本库创建
命令：git init
创建一个空的仓库（empty Git repository），当前目录下多了一个.git的目录，这个目录是Git来跟踪管理版本库的，默认是隐藏的，用ls -ah命令就可以看见。
![](https://static.liaoxuefeng.com/files/attachments/919020037470528/0)
### 3.添加文件
命令：git add <file>，把文件添加到暂存区。注意，可反复多次使用，添加多个文件；
命令：git commit -m <message>，把文件提交到仓库。-m后面输入的是本次提交的说明，可以输入任意内容
## 三、版本管理
### 1.状态查看
命令：git status，告知仓库当前的状态
命令：git diff，查看文件修改内容
### 2.版本回退
每修改一部分文件就可以“保存一个快照”，这个快照在Git中被称为commit。出错时可以从最近的一个commit恢复，然后继续工作。
命令：git log，显示从最近到最远的提交日志
命令：git reset --hard HEAD^，回退到上一个版本
其中，在Git中，用HEAD表示当前版本，上一个版本就是HEAD^，上上一个版本就是HEAD^^，往上100个版本写100个^比较容易数不过来，所以写成HEAD~100。
若想回到最新版本，只要上面的命令行窗口还没有被关掉，就可以往上找到对应的commit id是1094adb...，于是就可以指定回到未来的某个版本：git reset --hard 1094a
命令：git reflog，用来记录你的每一次命令
### 3.撤销修改
命令：git checkout -- file，丢弃工作区的修改
命令：git reset HEAD <file>，可以把暂存区的修改撤销掉（unstage），重新放回工作区
### 4.删除文件
命令：git rm file，从版本库中删除该文件，然后commit
## 四、远程仓库
### 1.添加到远程
命令：git push origin master，把本地master分支的最新修改推送至GitHub
### 2.关联远程库
命令：git remote add origin git@server-name:path/repo-name.git
### 3.克隆远程库
命令：git clone url
## 五、分支管理
### 1.创建分支
命令：git branch branch_name | git checkout -b branch_name | git switch -c branch_name，后两个创建新分支并切换
### 2.合并分支
命令：git merge branch_name，合并指定分支到当前分支
命令：git merge --no-ff -m "note" branch_name，通常，合并分支时，如果可能，Git会用Fast forward模式，但这种模式下，删除分支后，会丢掉分支信息。如果要强制禁用Fast forward模式，Git就会在merge时生成一个新的commit，这样，从分支历史上就可以看出分支信息。
### 3.删除分支
命令：git branch -d branch_name
### 4.查看分支
命令：git branch
### 5.切换分支
命令：git checkout branch_name | git switch branch_name
### 6.分支冲突
Git用<<<<<<<当前分支，=======，待合并分支>>>>>>>标记出不同分支的内容，手动合并
### 7.stash命令
命令：git stash，把当前工作现场“储藏”起来，等以后恢复现场后继续工作
命令：git stash list，查看存储情况
命令：git stash apply + git stash drop | git stash pop，恢复工作现场
### 8.rebase
命令：git rebase，把分叉的提交历史“整理”成一条直线，看上去更直观。缺点是本地的分叉提交已经被修改过了。
## 六、标签
### 1.概念
发布一个版本时，通常先在版本库中打一个标签（tag），这样，就唯一确定了打标签时刻的版本。将来无论什么时候，取某个标签的版本，就是把那个打标签的时刻的历史版本取出来。所以，标签也是版本库的一个快照。Git的标签虽然是版本库的快照，但其实它就是指向某个commit的指针，所以，创建和删除标签都是瞬间完成的。tag就是一个让人容易记住的有意义的名字，它跟某个commit绑在一起
### 2.创建标签
命令：git tag tag_name，默认标签是打在最新提交的commit上
### 3.查看标签
命令；git tag
命令：git show tag_name，查看标签信息
### 4.删除标签
命令：git tag -d tag_name
### 5.推送标签到远程
命令：git push origin tag_name