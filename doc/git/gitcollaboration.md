# 使用 Git 和他人协同
**Git** 的详细安装与说明已经在[这里](../git/githelper.md)介绍。这个章节将主要说明如何将自己写的Markdown文档上传到本仓库，同时，该方法也使用于其他仓库的协同。  
> 本章节基于Windows平台，且已经按[这里](../git/githelper.md)安装了**Git** 。
## 1 命令行操作 Git 的方法{#title1}
- 打开一个准备存储Git仓库的文件夹
- 在文件夹空白的地方**右键**打开菜单树
- 选择 `Open Git Bash here` 点击  

将会打开一个Git内置的控制台窗口，我们将在该窗口上进行一些协同操作，如图所示：  
![gitbashinit](./pic/gitbashinit.JPG){width=600}  
## 2 克隆服务器上的仓库{#title2}
将服务器上已经存在的仓库克隆到自己的电脑中，打开一个准备存放本仓库的文件夹，**右键**文件夹空白的地方选择并点击 `Open Git Bash here`。  
- 从指定地址克隆仓库  
```
git clone http://git-robotlab.cpolar.cn/document/tutorial.git
```  
- 进入仓库名的目录  
```  
cd tutorial
```  
这时，你将发现终端显示仓库的主分支为`main`。
- 查看本地仓库所有分支
```
git branch
```
为了不污染原始分支，我们需要签出一个属于自己的分支。
- 签出一个自己的分支  
```
git checkout -b {your name of pinyin}
```
example as:
```
git checkout -b jinrongtong
```
再次执行命令`git branch`，可以看见仓库已经从`main`签出了名为`jinrongtong`的分支，且后续增删改的操作都在这个分支下进行，如图：  
![gitcheckoutbranch](./pic/gitcheckoutbranch.JPG){width=600}  

到此，从服务器仓库克隆一个代码项目的步骤结束。

## 3 在编辑器中修改内容{#title3}  

在任何编辑器或是IDE中编辑我们的代码和文档，如`VisualStudio`，`VSCode`，`QtCreate`，`记事本`。

## 4 推送本地修改到服务器仓库  
假设，我们对工程目录中的文档进行了一部分修改，我们想要对其进行版本管理，且上传到服务器仓库，与其他人写的内容进行合并。

通过[前面的小节](#title1)说明的方法，我们在工程目录中包含`.git`的文件夹下打开`Git Bash`。

能够让`Git`起作用的原因是，在该目录下有一个隐藏文件夹`.git`。  

- 查看本地仓库状态
```
git status
```
![gitstatus](./pic/gitstatus.JPG)

上图中说明了当前所在分支名为`jinrongtong`，同时有一些改动。git建议我们使用以下两条命令：  
- 更新即将提交的内容
```
# 更新指定文件或文件夹
git add <file>...

# 更新整个目录
git add .
```
由于改动量只有一个文件，我们直接使用命令`git add .`更新整个文件夹。

正常情况下将会不有任何提示信息，此时，再次运行命令`git status`查看仓库状态时，原来的红色字变成了绿色，如图：  
![gitadd](./pic/gitadd.JPG)  
- 提交修改到本地仓库
```
git commit
```
执行该命令后，git bash 将会进入vi 编辑器的界面。在这里，我们撰写一些简单的，关于本次提交的信息。  
![](./pic/gitcommitvim.JPG)  

应[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)要求，我们使用[关键字](../git/githelper.md/#关键字)标注信息。  

关于 vi 的编辑，此处我们只需要简单的几个快捷键即可，更复杂的可以到 [vi 菜鸟教程](https://www.runoob.com/linux/linux-vim.html) 学习  
 
- `i` -- 切换到输入模式，在光标当前位置开始输入文本。
- `esc` -- 退出插入模式。
- `:` -- 切换到底线命令模式，以在最底一行输入命令。
- `:w` -- 保存文件。
- `:q` -- 退出 Vim 编辑器。
- `:wq` -- 保存文件并退出 Vim 编辑器。
- `:q!` -- 强制退出Vim 编辑器，不保存修改。
- `Insert` -- 切换光标为输入/替换模式，光标将变成竖线/下划线
- `ESC` --退出输入模式，切换到命令模式  

通过按 `i` 进入输入模式，然后在第一行光标位置输入  
```
docs: 修改PCL文档大标题
```  
![](./pic/gitcommit.JPG)  
按 `ESC` 退出编辑模式，然后输入`:wq`保存输入并退出。如下图：  
![](./pic/gitcommitwq.JPG)   
![](./pic/gitcommitend.JPG)  

- 查看 git n条日志
```
git log -n
```
![](./pic/gitlog.JPG)  

- 将当前修改推送到服务器仓库
```
git push
```
![](./pic/gitpushfatal.JPG)  
注意，Git提示错误 `fatal: The current branch jinrongtong has no upstream branch.`，同时建议我们先将本地分支与远端分支建立联系。
- 执行Git提示的命令，关联远端的分支`jinrongtong`
```
git push --set-upstream origin jinrongtong
```
![](./pic/gitpush.JPG)  
> 如果已经做过关联的，不需要再去执行 `--set-upstream`  

如上图所示，本地仓库中的修改已经成功推送到远端。  
## 5 新建合并请求
前往服务器上的代码仓库 [https://git-robotlab.cpolar.cn/](https://git-robotlab.cpolar.cn/)，进入`tutorial`仓库。

- 找到**代码/合并请求**
- 新建合并请求，源分支选择自己推送的分支，目标分支选择主分支。
![newmerge](./pic/newmerge.JPG){width=600}  
- 填写合适的标题，按[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)要求，如`docs: 修改PCL文档大标题`。  
- 填写合适的描述，该描述支持Markdown语法，如`作为教程编写示例，简单改动`。  
- 选择指派人为仓库管理员。
- 如果有其他审核者，可以选择多名审核者。
- 如果待合并的分支涉及里程碑的事件，可以添加里程碑。
- 如果有标签，可以添加标签。
- [x] 接受合并请求时删除源分支。
- [ ] 接受合并请求时压缩提交。

然后，**创建 合并请求**  

## 6 与主分支保持同步
再多人协作时，每个人的修改都会被合并到主分支`main`，同时，没有人可以直接对主分支进行修改。
> 老的Git系统里的的主分支命名为master，后来因为这个单词具有奴隶的含义，遂改用main为主分支的默认名。  

当其他人的修改被审查通过，合并到主分支之后，我们应该同步自己本地的分支与服务器上的一致。
> 在每一次修改本地仓库前，应该执行命令与远端仓库同步。  

- 确保主分支是最新的
```
# 拿取最新的远程的主分支 (如果主分支名为master, 修改以下的main为master)
git fetch origin
```
- 确保在自己的分支下执行
```
- 切换到自己的分支
git checkout my_branch_name

- 改变自己分支的基 (如果主分支名为master, 修改以下的main为master)
git rebase origin/main
```  
>[Git 分支 - 变基](https://git-scm.com/book/zh/v2/Git-%E5%88%86%E6%94%AF-%E5%8F%98%E5%9F%BA)  

如果在变基的过程中得到提示，产生了合并冲突，请在解决合并冲突后，执行 `git rebase --continue`。


## 7 解决合并冲突  

在合并主分支的更改时，有可能会发生合并冲突。当对文件的同一行进行竞争更改时，或者当一个人编辑文件而另一个人删除同一文件时，会发生合并冲突。

#### 7.1 竞争行更改合并冲突

要解决由竞争行更改导致的合并冲突，您必须从新提交的不同分支中选择要合并的更改。

例如，如果你和另一个人都在同一存储库不同分支的同一行中编辑了本文件，则在尝试合并这些分支时会发生合并冲突错误。 必须使用新提交解决这一合并冲突，然后才能合并这些分支。  
- 查看受冲突影响的文件列表
```
git status
```
- 使用熟悉的文本编辑器，例如 vscode, gedit 等。打开提示的受冲突的文件。

- 冲突标记为 `<<<<<<< HEAD`, `=======`, `>>>>>>> BRANCH-NAME`。请搜索这些标记，以找到冲突的部分。如
```
 If you have questions, please
 <<<<<<< HEAD
 open an issue
 =======
 ask your question in IRC.
 >>>>>>> branch-a  
 channel if it's more urgent.
```
- 请决定需要保留的部分，删除不需要的部分，抑或是修改为全新的内容。删除冲突标记，`<<<<<<< HEAD`, `=======`, `>>>>>>> BRANCH-NAME`，并在最终的合并中进行所需的更改。如  
```
If you have questions, please open an issue or ask in our IRC channel if it's more urgent.
```  
- 添加或暂存您的更改
```
git add path\to\file_name
# or
git add .
```
- 提交您的更改及注释。
```
git commit -m "message"
```
## 8 说明
1. 谨慎使用 `git pull` 这种拉取命令，该命令的后果会将其他分支已经提交的内容，被你的分支再次提交。
如果需要更新分支，使用 `git fetch origin`  && `git rebase origin xxx` (当 xxx = master 时表示与主分支同步) 
2. `git reset --soft xxxxxx` (xxxx 是一串数字+字母的字符，表示了某一次提交，或者由 git reflog 中显示的某一次操作记录 ) 
`--soft` 保留当前和要重置的所有分支的修改 
`--hard` 放弃所有修改
该命令用于回退操作到指定时刻（时刻由 `git reflog` 或者 commit 的哈希值定义）
3. 如果提交中包含了不想提交的内容，使用 `git log` 或者 `git reflog` 找到想撤回的时刻，记录哈希值 xxx，调用 `git reset --hard xxx` 。
4. 然后覆盖提交 `git add .` && `git commit --amend` && `git push -f`
5. 删除分支的命令 `git branch -D branch_name`  
6. 习惯使用 `git status` ，`git log`  ，`git reflog` ，`git branch` ，`gitk` 查看代码与参库的状态 
7. 经常使用 `git fetch origin`  && `git rebase origin master` 与主分支保持同步
8. 使用 `git stash` 将当前工作内容放在暂存区，使用 `git stash pop` 取出最近一次存在暂存区的工作

## 9 场景说明
### 1 同时开展多项工作
如果正在执行工作A ，需要同时开展工作B 
- 保存 工作A 的内容 
```sh
git add .    (保存所有工作内容)
git stash    （工作内容先放暂存区)
```
- 迁出新的工作分支 
```sh
git checkout -b xxx_B origin/master (从远程主分支迁出新的 xxx_B 本地分支)
```
- 进行工作 B 



临时保存工作内容除了使用暂存区功能，也可以先提交当前工作内容。
```sh
git commit -m "未完成的A 工作"
```
然后 迁出新分支 进行工作B
当想回过来A 工作时， 最后的提交可以使用覆盖上一次提交的命令
```sh
git commit --amend 
```
同时编辑提交信息为 完成的 消息 `"feat: xxxxx"`