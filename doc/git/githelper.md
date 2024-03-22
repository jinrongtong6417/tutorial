# Git
[Git 菜鸟教程](https://www.runoob.com/git/git-tutorial.html)
## Windows安装
- 下载 [git](https://git-scm.com/download/win)
- 启动安装包，开始安装
- Information 页面不做修改，Next
- Select Destination Location 页面选择安装目录，Next
- Select Components 页面不做修改，Next
- Select Start Menu Folder 页面不做修改，Next
- Choosing the Default editor used by Git 页面选择git默认的编辑器，这里使用Vim，不做修改，Next
- Adjusting the name ... new repositories 页面选择默认分支名，修改为`Override the Default ... new repositories`， 即设置默认分支名为`main`，Next
- Adjusting your PATH environment 页面不做修改，Next
- Choosing the SSH executable 页面不做修改，Next
- Choosing HTTPS transport backend 页面不做修改，Next
- Configuring the line ending conversions 页面不做修改，Next
- Configuring the terminal ... Git Bash 页面不做修改，Next
- Choosing the default behavior of "git pull" 页面不做修改，Next
- Choose a credential helper 页面不做修改，Next
- Configuring extra options 页面不做修改，Next
- Configuring experimental options 页面不做修改，Install
- 等待安装结束即可  

[此处](https://juejin.cn/post/7122763383836770335)有图文并茂的安装教程

## Linux安装
ubuntu 终端输入命令
```
sudo apt-get install git
``` 

## Git初始化设置
git 初始化

```
git config --global user.name "Your Name" # 自己的 Gitlab 用户名
git config --global user.password  "Your password" # 自己的 Gitlab 用户密码
git config --global user.email "email@example.com" # 自己的 Gitlab 账号绑定的邮箱
git config --global core.editor vim
git config --global credential.helper store # 免账号密码执行fetch pull push等指令（注意：第一次使用用http协议 clone 时需输入一次用户名密码。）
git config --global pull.rebase true # 默认pull使用rebase策略
# 查看config内容
git config -l

```

##### .gitignore

### 关键字
在使用Git进行版本控制时，可以采用一种通用的提交消息规范，以提高团队协作和代码审查的效率。一种常见的提交消息规范是使用 [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)规范，它使用一些预定义的关键字来标识提交的类型和目的。以下是一些常见的关键字和它们的含义：

- feat: 新功能（feature）：表示提交引入了新的功能、功能改进或添加新的功能点。
- fix: 修复（fix）：表示提交修复了一个Bug或解决了一个问题。
- refactor: 重构（refactor）：表示提交对代码进行了重构，但没有添加新功能或修复Bug。
- docs: 文档（docs）：表示提交更新了文档，例如README文件、文档注释等。
- style: 格式（style）：表示提交对代码的格式进行了修改，如缩进、空格、格式化等，但没有改变代码的逻辑。
- chore: 杂务（chore）：表示提交执行了与构建、工具、依赖管理等相关的杂务任务。
- test: 测试（test）：表示提交添加或修改了测试用例。
- perf: 性能（perf）：表示提交对代码进行了性能优化。
- ci: 持续集成（ci）：表示提交对持续集成配置进行了修改。
- revert: 撤销（revert）：表示提交撤销了之前的提交。