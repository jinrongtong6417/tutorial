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
# 切换到本地主分支
git checkout main

# 拉取远端主分支到本地主分支
git pull origin main
```
- 切换到分支并拉取最新文件，当我们在请求合并时勾选了删除源分支，该步骤可不执行。
```
# 切换到自己分支
git checkout your_branch

# 拉取远端该分支到本地该分支
git pull origin your_branch
```
- 合并主分支到自己分支
```
# 切换到自己分支
git checkout your_branch

# 将主分支合并到自己分支
git merge main
```  
- 解决合并冲突  

在合并主分支的更改时，有可能会发生合并冲突。合并冲突是指在合并过程中存在不一致的更改，需要手动解决。当发生合并冲突时，Git会将存在冲突的文件标记为包含冲突的部分，并提供相应的标记。解决合并冲突的一般步骤如下：

1. 打开包含冲突的文件，并查找冲突标记。
2. 通过手动编辑文件，选择要保留的更改。
3. 保存文件，并使用git add命令将解决冲突后的文件标记为已解决。
4. 最后，使用git commit命令提交解决冲突的更改。  

>TODO: 遇到时更新解决方法  

**然后回到[第 3 节](#title3)可以继续对文档或者代码做出修改了。**  