# 怎么写一篇教程  

- 作者：金荣通
- 编写日期：2024.03.21  

这篇教程将会教会我们怎么利用手上的工具，写好一篇文档。这种文档的编写，我们写者不需要注重格式，而只需要尽情的码字即可。  
将会用到的工具下载和相关文档的链接：    
- [VSCode (System Installer)](https://code.visualstudio.com/docs/?dv=win64)
- [Markdown 教程](https://markdown.com.cn/basic-syntax/)
- [Git](../git/githelper.md)

## 1 写作工具 VSCode
作为宇宙第一的文本编辑器，这是我们用于写作的基本平台。  
### 1.1 下载 VSCode (System Installer)

[VSCode](https://code.visualstudio.com/Download) 有不同平台的安装包，我们选择 `System System Installer x64` 下载，并再下载完成后安装即可，如下所示：  
![vscode_download](./pic/vscode_download.JPG){width=600}  
### 1.2 安装必要的 VSCode 组件  
VSCode 是一个文本编辑器，但是他具备丰富的插件功能，安装了不同的插件之后，VSCode将变的非常有用。  
我们需要安装插件 `Markdown Preview Enhanced`。  

- 在VSCode界面的左侧边栏找到组件按钮，![vscode_component](./pic/vscode_component.JPG){height=32}  
- 在搜索框中检索 `Markdown Preview Enhanced`，并点击**安装**。  

该插件是一个Markdown文件的实时预览工具。  

## 2 写作方式 (Markdown)  
Markdown是一种轻量级标记语言，排版语法简洁，让人们更多地关注内容本身而非排版。它使用易读易写的纯文本格式编写文档，可与HTML混编，可导出 HTML、PDF 以及本身的 .md 格式的文件。因简洁、高效、易读、易写，Markdown被大量使用，如Github、Wikipedia、简书等。  

千万不要被「标记」、「语言」吓到，Markdown的语法十分简单，常用的标记符号不超过十个，用于日常写作记录绰绰有余，不到半小时就能完全掌握。  

就是这十个不到的标记符号，却能让人优雅地沉浸式记录，专注内容而不是纠结排版，达到「心中无尘，码字入神」的境界。   

Markdown同时还支持 Latex 语法的数学公式。  

不同的平台虽然都叫Markdown，但是本身Markdown只是一种语法，根据平台的渲染方式不同，将会有其他的一些语法扩展。其中我们前面安装的插件 `Markdown Preview Enhanced` 可以渲染数学公式。
- [x] 务必简单浏览 **Markdown 基础教程**。 
- [Markdown 基础教程](https://markdown.com.cn/) 
- [GitLab Markdown 中文](https://www.bookstack.cn/read/gitlab-doc-zh/docs-408.md)
- [GitLab Markdown 英文原文](https://docs.gitlab.com/ee/user/markdown.html)
- [GitHub Markdown Math](https://docs.github.com/zh/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions)

[文档样例](./exampledoc.md)

## 3 使用 Git 和他人协同
>本章节的最新内容，请移步查看 [tutotial/doc/git/gitcollaboration.md](../git/gitcollaboration.md)，这里将不再做更新。    

**Git** 的详细安装与说明已经在[这里](../git/githelper.md)介绍。这个章节将主要说明如何将自己写的Markdown文档上传到本仓库，同时，该方法也使用于其他仓库的协同。  
> 本章节基于Windows平台，且已经按[这里](../git/githelper.md)安装了**Git** 。
### 3.0 命令行操作 Git 的方法
- 打开一个准备存储Git仓库的文件夹
- 在文件夹空白的地方**右键**打开菜单树
- 选择 `Open Git Bash here` 点击  

将会打开一个Git内置的控制台窗口，我们将在该窗口上进行一些协同操作，如图所示：  
![gitbashinit](../git/pic/gitbashinit.JPG){width=600}  
### 3.1 克隆服务器上的仓库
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
![gitcheckoutbranch](../git/pic/gitcheckoutbranch.JPG){width=600}  

到此，从服务器仓库克隆一个代码项目的步骤结束。

### 3.2 利用VSCode写Markdown语法的文章
打开[第一章](#1-写作工具-vscode)安装好的VSCode，通过`打开文件夹`的方式，选择[上一小节](#31-克隆服务器上的仓库)克隆的仓库目录`tutorial`。VSCode将会询问是否信任文件夹中文件的作者，我们选择`是，我信任此作者`。  
![vscodeopenfolder](./pic/vscodeopenfolder.JPG){width=600}  

在左边的目录树中，可以发现已经打开了工作目录。我们称其为工作空间。  

作为参考，可以学习这篇关于[opencv部署](../opencv/configureopencv.md)的Markdown实现。

为了统一管理图片资源等外部文件，在目录下新建 `pic`文件夹存放图片资源，同时在 `.md` 文件中利用相对路径引用的方式显示图像。
```
![image name](../git/pic/imagename.jpg){width=600}
```
例如，我们可以在`pointcloudlibrary`文件夹下新建`pic`文件夹和`pcl.md`Markdown文档。那么`pic`文件夹中的图片，相对于`pcl.md`文件的相对路径就是`./pic/xxxxx.jpg`。

- [Markdown 图片语法](https://markdown.com.cn/basic-syntax/images.html)

那么，一边参考Markdown语法，一边开始写**实验记录**、**文档教程**、**读书笔记**吧。  

### 3.3 推送本地修改到服务器仓库  
假设，我们对`tutorial/doc/pointcloudlibrary/pcl.md`文档进行了一部分修改，我们想要对其进行版本管理，且上传到服务器仓库，与其他人写的内容进行合并。

通过[前面的小节](#30-命令行操作-git-的方法)说明的方法，我们在文件夹`tutorial`下打开`Git Bash`。

能够让`Git`起作用的原因是，在该目录下有一个隐藏文件夹`.git`。  

- 查看本地仓库状态
```
git status
```
![gitstatus](../git/pic/gitstatus.JPG)

上图中说明了当前所在分支名为`jinrongtong`，同时有一些改动，如修改了文件`pcl.md`。git建议我们使用以下两条命令：  
- 更新即将提交的内容
```
# 更新指定文件或文件夹
git add <file>...

# 更新整个目录
git add .
```
由于改动量只有一个文件，我们直接使用命令`git add .`更新整个文件夹。

正常情况下将会不有任何提示信息，此时，再次运行命令`git status`查看仓库状态时，原来的红色字变成了绿色，如图：  
![gitadd](../git/pic/gitadd.JPG)  
- 提交修改到本地仓库
```
git commit
```
执行该命令后，git bash 将会进入vi 编辑器的界面。在这里，我们撰写一些简单的，关于本次提交的信息。  
![](../git/pic/gitcommitvim.JPG)  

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
![](../git/pic/gitcommit.JPG)  
按 `ESC` 退出编辑模式，然后输入`:wq`保存输入并退出。如下图：  
![](../git/pic/gitcommitwq.JPG)   
![](../git/pic/gitcommitend.JPG)  

- 查看 git n条日志
```
git log -n
```
![](../git/pic/gitlog.JPG)  

- 将当前修改推送到服务器仓库
```
git push
```
![](../git/pic/gitpushfatal.JPG)  
注意，Git提示错误 `fatal: The current branch jinrongtong has no upstream branch.`，同时建议我们先将本地分支与远端分支建立联系。
- 执行Git提示的命令，关联远端的分支`jinrongtong`
```
git push --set-upstream origin jinrongtong
```
![](../git/pic/gitpush.JPG)  
> 如果已经做过关联的，不需要再去执行 `--set-upstream`  

如上图所示，本地仓库中的修改已经成功推送到远端。  
### 3.4 新建合并请求
前往服务器上的代码仓库 [https://git-robotlab.cpolar.cn/](https://git-robotlab.cpolar.cn/)，进入`tutorial`仓库。

- 找到**代码/合并请求**
- 新建合并请求，源分支选择自己推送的分支，目标分支选择主分支。  
![newmerge](../git/pic/newmerge.JPG){width=400}  
- 填写合适的标题，按[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)要求，如`docs: 修改PCL文档大标题`。  
- 填写合适的描述，该描述支持Markdown语法，如`作为教程编写示例，简单改动`。  
- 选择指派人为仓库管理员。
- 如果有其他审核者，可以选择多名审核者。
- 如果待合并的分支涉及里程碑的事件，可以添加里程碑。
- 如果有标签，可以添加标签。
- [x] 接受合并请求时删除源分支。
- [ ] 接受合并请求时压缩提交。

然后，**创建 合并请求**  

### 3.5 与主分支保持同步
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

**然后回到[3.2节](#32-利用vscode写markdown语法的文章)可以继续对文档或者代码做出修改了。**  