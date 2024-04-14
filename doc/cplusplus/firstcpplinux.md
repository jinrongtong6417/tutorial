# Hello World  
作者：金荣通  
日期：2024年4月14日

## 安装编译环境

安装 CMake
```
sudo apt-get install cmake

# 使用以下命令查看 CMake 版本，以验证安装是否成功
cmake -version
```
安装 g++ 编译器
```
sudo apt-get install build-essential

# 使用以下命令查看 g++ 版本，以验证安装是否成功
g++ -v
```

## 创建工程

进入家（home）目录
```
cd ~
```
创建工程文件夹
```
sudo mkdir hello-world
# 用 ls 命令查看当前文件下的所有文件和文件夹
```
进入工程文件夹
```
cd hello-world
```
创建 CMakeLists.txt 文件 和 main.cpp 文件
```
sudo touch CMakeLists.txt main.cpp
```
可以使用 `ls` 命令查看当前文件下的所有文件和文件夹。  

使用文本编辑器 `nano` 编写 `main.cpp` 代码
```
sudo nano main.cpp

# 保存            ctrl + s
# 退出文本编辑     ctrl + x
```
![nanohelloworld](./pic/nanohelloworld.png){width=600}  

编写CMakeLists.txt 编译脚本
```
sudo nano CMakeLists.txt
```
![nanocmakelists](./pic/nanocmakelists.png){width=600}  

最后的目录结构如下  
```
hello-world
|-CMakeLists.txt
|-main.cpp
```
## 编译工程

在hello-world目录下创建`build`文件夹，并进入该文件夹  
```
sudo mkdir build
cd build
```
使用cmake系统配置编译
```
cmake ..
```
`..` 的意思是指当前文件夹的父文件夹，在此处也就是`hello-world`的意思，`..` 代表的是相对路径。  
![cmakehelloworld](./pic/cmakehelloworld.png){width=600}   

使用 g++ 编译代码，生成可执行程序 `helloworld`
```
# 在build文件夹下执行
make
```
![makehelloworld](./pic/makehelloworld.png){width=600}   

利用 `ls` 查看生成了什么文件。  
![makels](./pic/makels.png){width=600}  
``` c++ 
CMakeCache.txt      ///> cmake 缓存文件，每次运行 cmake 时会自动生成
CMakeFiles          ///> 一个文件夹
cmake_install.cmake ///> 配置了安装信息的文件，对命令 make install 起作用
helloworld          ///> 编译生成的可执行文件
Makefile            ///> cmake 配置时生成的 make 系统的文件
```
也就是说，以上文件，除了编译生成的可执行文件是我们多需要的，其他的文件可以不用理会。
> 编译生成的可执行文件名与 CMakeLists.txt 中 add_executable(<target_name> <src_files>) 的 <target_name> 相同  

## 启动可执行程序
打印hello world
```
sudo ./helloworld
```
可以看到，命令行输出了
```
hello world。
```
## 结束  
通过此次实验，我们可以发现以下几点：
- CMake 可以管理项目工程，经由 cmake 可以生成 Makefile 文件。
- 编译是由 make （g++）进行的，他是通过 Makefile 文件的指导，对main.cpp进行编译。
- 查看 Makefile 文件内容可知，Makefile文件的编写过于复杂，不利于程序员快速进行编译，也不利于大型项目管理，因此才诞生了 cmake。  
- 不需要具有用户交互界面的IDE，也可以编写代码生成可执行程序。s