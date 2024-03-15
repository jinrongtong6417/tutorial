## 安装Visual Studio 2022

> Visual Studio 2022 是微软公司的编程IDE (Integrated Development Environment，集成开发环境，其包括代码编辑器、编译器、调试器和图形用户界面等工具。) 

* [visual Studio 2022](https://visualstudio.microsoft.com/zh-hans/vs/)

下载 `Enterprise 2022` 版本

下载的文件为 `Visual Studio Setup.exe`

## 选择安装组件

* 双击打开 `Visual Studio Setup.exe` ，点击`继续` 等待其更新结束。
* 勾选组件 `使用C++的桌面开发`
![installc++](./picture/2.PNG "installc++")  
* 在右侧确认勾选了 `用于 Windows 的 c++ CMake 工具`
![installCMake](./picture/3.PNG "installCMake")  
* 可修改安装位置（也可以不修改）
![isntallpath](./picture/1.PNG "installpath")  
* 点击安装，等待安装结束

## 安装收尾

在安装结束，并启动 `visual Studio 2022` 后会提示登录Visual Studio，
1. 如果你有微软账户，可以直接登录
2. 没有微软账户，可以创建账户再登录
3. 我不想登录，那就点击 `暂时跳过此项`  

tips: 如果登录了账户，`visual Studio 2022` 将会将你的软件界面设置、字体偏好等同步到云端

* 个性化visual studio
在 `开发设置` 中选择 `Visual C++`, `颜色主题` 我更喜欢浅色， 有人说深色高级，但是我看的比较模糊，因此我选择了浅色，这个可以自由选择。
选择结束后，`启动 Visual Studio`

* 开始使用
该界面中，会显示你以往所打开过的项目，但因为我们是第一次打开，所以左侧的列表是空的。
如下图，我们一般常用到后三个功能，这里我们先点击最底下的蓝色小字 `继续但无需代码`
![startuse](./picture/5.PNG "startuse")  

* Visual Studio 主界面
显示了新增功能，想看的可以简单浏览一下
接下来我们先注册一下 `visual Studio 2022`
如下图，打开注册窗口
![register](./picture/6.PNG "register"){width=500}  
如下图，可以看到 `许可证: 30天试用(评估期)`
![register](./picture/7.PNG "register"){width=500}  
点击`使用产品密钥解锁`，输入密钥 `VHF9H-NXBBB-638P6-6JHCY-88JWH`, 然后应用即可。

## Hello World

> 接下来编写第一个代码 `Hello World` ，不同的是，我们用CMake来编译！

> * CMake 介绍
> 在所有的编译工具中，CMake起到了跨平台，跨Make工具的作用
> 有人评价CMake ： **CMake is CMake, Other is Other**
> 包括 Opencv 库，也是用CMake 管理编译的。所以，学习CMake将是以后的主流  
> 有些更加深入的奇闻轶事，感兴趣的可以去B站检索`CMake`，或者浏览[CMake官方网站](https://cmake.org/)

### 创建工程目录

* 在任何你喜欢的地方，新建文件夹，我将其命名为 `studycplusplus`。
> cplusplus 是C++ 的名字，"+" 就是 “plus”，比如 “一加手机” 是 “one plus” :)  
> 微软的C#，是C++++，“++++” 就组成了 “#” :)

* 如下图，在文件夹中新建文本文件 `CMakeLists.txt`
![createdir](./picture/4.PNG "createdir")  
> **CMakeLists.txt** 是CMake 编译体系的核心文件，工程目录下需要被编译的文件夹中 都应该包含一个`CMakeLists.txt`文件

* 启动安装好的 `visual Studio 2022`
* 打开本地文件夹, 选择前面的工程目录 `studycpluscplus`

* 如下图
![mainwindow](./picture/8.PNG "mainwindow"){width=500}  
**解决方案资源管理器** 是工程目录树
**输出** 是信息窗口，可以选择 `显示输出来源` 切换不同的信息提示 
**剩余的中间部分是文件编辑区**

* 如下图，右键左侧文件夹项 `studycpluscplus` 添加 -> 新建文件，将其命名为main.cpp
![maincpp](./picture/9.PNG "maincpp")  

* 如下图，双击打开文件 `main.cpp`, **手敲** [代码](https://www.runoob.com/cplusplus/cpp-tutorial.html) 到文件中，并保存。**要熟练使用 ctrl+s 保存文件**

![main](./picture/10.PNG "main")  

* 到此，我们的代码以及准备好了，接下来需要利用 `CMakeLists.txt` 文件将其编译运行。

* 如下图，双击打开 `CMakeLists.txt` 文件，**手敲** cmake语句，并保存。
**要熟练使用 ctrl+s 保存文件**

![cmake](./picture/11.PNG "cmake")  

* 语句释义
```cmake
# 声明cmake最小版本要求
cmake_minimum_required(VERSION 3.8) 

# 声明项目名称和代码语言 “x” 就是 “+”
project(helloworld CXX)

# 将 main.cpp 文件编译成可执行文件 helloworld.exe
add_executable(helloworld main.cpp)
```

**tips:** cmake 能做的不止这些，但是初学者只需要这三句就可以运行程序，以后的学习再逐渐深入。

* 到此我们已经具备运行代码的所有条件了。
* 如下图，点击界面上方绿色按钮`选择启动项`中的下拉小按钮，选择`helloworld.exe`。
![run](./picture/12.PNG "run")  

* 如果没有`helloworld.exe`，按下图重新配置
![refrsh](./picture/13.PNG "refrsh")  

* 然后就可以点击 `helloworld.exe` 运行程序了，如下图
![refrsh](./picture/14.PNG "refrsh")  

## 武功秘籍
[《武功秘籍之菜鸟教程》](https://www.runoob.com/cplusplus/cpp-tutorial.html)
[《武功秘籍之c++进阶》](https://www.bilibili.com/video/BV1Vf4y1P7pq/?vd_source=f21219431860c8ddd365b54ef0e8f070)
[《武功秘籍之编译是什么》](https://www.bilibili.com/video/BV1iF411c7N8/?spm_id_from=..search-card.all.click&vd_source=f21219431860c8ddd365b54ef0e8f070)
[《武功秘籍之MakeFile》](https://www.bilibili.com/video/BV188411L7d2/)
[《武功秘籍之CMake》](https://www.bilibili.com/video/BV1bg411p7oS/)