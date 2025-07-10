# Windows上安装Qt5.15.2教程
1.下载安装地址：https://download.qt.io/official_releases/online_installers/
选择第一个
![image](./pic/image.png)

2.使用清华镜像源安装快很多，操作：  
2.1在上一步下载的安装包目录下打开cmd，执行`.\qt-online-installer-windows-x64-4.10.0.exe --mirror https://mirrors.tuna.tsinghua.edu.cn/qt`  
![image](./pic/image-1.png)

3.安装时需要登陆，因此先注册qt账号，已有账号的直接登录即可。
3.1. 搜索 https://account.qt.io进入Qt Account界面。
3.2. 点击Create Qt Account 创建账号。创建完成就有了账号。Qt会往所填邮箱里发一封邮件，需要验证。
3.3. 点击邮箱中的网址。接着输入姓名信息和选择国家等，可以不写城市和电话，勾选同意条款点击comfirm完成验证。

4.安装选项时记得勾选自定义安装  
![image](./pic/70b20475ab510d5a92247b419054694.png)

5.右上角选择Archive选择显示历史版本  
![image](./pic/25cde6af490b3135cbc861b5a35dd85.png)

6.勾选以下选项之后等待安装  
```
Qt 5.15.2
├── MSVC 2019 64-bit
├── Qt Debug Information Files
├── Sources
```
其中Build Tools选项下默认勾选了CMake 3.30.5和Ninja 1.12.1。
![image](./pic/5a9ac6475233a930ad52a2effd93823.png)
