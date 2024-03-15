 OpenCV 第一步  
========================
本教程旨在记录Opencv的下载、安装、环境配置过程，以及 CMake 中 OpenCV 的使用。

## 1. 下载opencv
截止2023年3月11日（本节撰写的日期），opencv的版本已经更新到`Version 4.7.0`, 但本教程使用`version 4.5.5`。
不管版本如何，基本步骤不变，读者可自行决定使用的版本。

> 如需要 `version 4.5.5` 版本，可前往[`实验室网盘-共享安装包`](http://125.217.56.112/s/pzNFeCYQdx3y4ec)处下载，也可前往[`官网`](https://opencv.org/releases/)下载  
>安装包为`opencv-4.5.5-vc14_vc15.exe`  
>压缩包`opencv-4.5.5.zip`是opencv的源码

下载结束后双击安装到指定位置，编者将其**提取**到了D盘  
![extractingopencv](./picture/installopencv/1.PNG "extracting opencv"){height=150}  
之后点击`Extract`提取文件。
> TODO: 介绍目录每个文件的作用
## 2. 配置环境 
接下来需要将 OpenCV 目录`D:\opencv\build` 添加到系统变量中  
将OpenCV动态链接库的目录`D:\opencv\build\x64\vc15\bin`添加到系统变量路径中  

>一方面，在路径`D:\opencv\build`下，有两个 `.cmkae` 文件，这两个文件可以让CMake系统找到完整的OpenCV库路径，这是OpenCV团队提供的支持。
那么首先就是让CMake系统能够找到这两个文件，这也就是为什么要将`D:\opencv\build` 目录添加到系统变量中。CMake系统会在系统变量中寻找能够使用的第三方库。

>另一方面，windows系统中应用程序所需要的依赖，即动态链接库（dll），可以存在于应用程序所在同级目录下，也可以存在由环境变量 `Path` 所声明的目录下（不包括子目录）。

以上两个内容，确保了我们需要做一些设置，使我们能够正常编译、运行 opencv 程序。

### 对于windows10

* 设置系统变量 OpenCV_DIR

`win+r` 唤出`运行`，输入`sysdm.cpl`，将会打开`系统属性`窗口，
然后切换到`高级`选项卡，然后点击`环境变量`，将会打开如下窗口：

> 或者，右键`此电脑`，选择`属性`，在打开的页面中下拉，点击`高级系统设置`，
> 将会打开`系统属性`窗口，然后点击`环境变量`，将会打开如下窗口：

![envionmentvariables](./picture/environment/6.PNG "envionment variables"){width=400}  

在`系统变量(S)`中点击`新建(w)...`，创建一个新的系统变量，名字是`OpenCV_DIR`，值是OpenCV的提取路径。
在这里就是`D:\opencv\build`。

**这一步是让CMake能够根据特定的命名规则 “xxxxxx_DIR” 找到对应的库头文件和静态链接库（lib）。**

* 设置系统变量路径Path

在`系统变量(S)`中找到`Path`，双击`Path`或者点击`编辑(I)...`，
将会打开`编辑环境变量`窗口，如下所示：  

![editenvionmentvariables](./picture/environment/2.PNG "edit envionment variables"){width=400}  

点击`新建(N)`创建一条新的全局环境路径，然后将路径`%OpenCV_DIR%\x64\vc15\bin`输入文本框内，点击`确定`。  

**bin目录下有opencv编译成的的动态链接库（dll），将该目录添加到Path，应用程序在执行时就会找到它的依赖，并正常运行。**

> ***重启计算机***，使配置生效。  

这样，就在系统环境变量中添加了一条搜索opencv `dll`的路径，即动态链接库。  
该步的作用是将目录下的这些`exe`，`dll`文件，可以在系统全局上被搜索到，如图：  

![envionmentexecuted](./picture/environment/5.PNG "envionment executed")  

上图运行了`D:\opencv\build\x64\vc15\bin`路径下的`opencv_version.exe`可执行文件，读取到当前安装的opencv版本为`4.5.5`。

### 对于windows11

>Tips: windows11的配置过程与windows10相似，区别在于`环境变量`
窗口的打开方式不通，此处不再累赘。

### opencv 官方提供的环境配置脚本  

**已经经历过上述步骤的可以不进行本步骤。**  

打开OpenCV的安装目录`D:\opencv\build`，可以发现再该目录下有一个`CMD`批处理文件`setup_vars_opencv4.cmd`, 该文件可以自动配置opencv的系统环境。 

在文件管理器的地址栏输入`cmd`，打开命令行窗口, 如图

![envionmentfolder](./picture/environment/3.PNG "envionment folder")

然后输入`CMD`文件名`setup_vars_opencv4`，回车即可执行批处理, 如下图所示

![envionmentcmd](./picture/environment/4.PNG "envionment cmd")  

直接双击该批处理文件也可以执行命令，但是只有一闪而过的黑框，不利于判断是否安装成功。

到此，opencv在windows上的安装、环境配置已经结束。  

> **小结：** 不管是OpenCV，亦或是其他任何的第三方库，在将来读者会遇到更多的第三方库，他们要么官方提供了`.cmake`文件，要么没有提供。对于官方提供了`.cmake`文件的第三方库，我们可以按本教程的方法设置环境变量。而对于没有提供`.cmake`的库，我们也有以一种方法使CMake系统能够找到库。这个方法是编写一个 `Findxxxxx.cmake` 文件，具体内容暂不展开说明。

> TODO: 在Linux系统上安装opencv，请翻阅xxxxxxx

## 3. 第一个OpenCV程序

在本节中，读者将学会如何通过CMake加载OpenCV库，并通过CMake编译运行，包含了OpenCV代码的程序，程序的内容是读取并显示一张图片。

### 创建工程目录

* 在任何读者喜欢的地方，新建文件夹，我将其命名为 `OpencvTest`。

* 在该文件夹中新建文本文件 `CMakeLists.txt`

>**在第一个目录下，我们称其为项目文件夹，它还可以包含子项目文件夹，如下所介绍的。**

* 启动安装好的 `visual Studio 2022`
* 打开本地文件夹, 选择前面的工程目录 `OpencvTest`

* 如下图，右键左侧文件夹项 `OpencvTest` 添加 -> 新建文件夹，将其命名为 `example`
* 如下图，在`example`中 添加 -> 新建文件 ，命名为 `CMakeLists.txt`
* 如下图，在`example`中 添加 -> 新建文件夹 ，命名为 `openimage`

> **tips:** 在任何可能参与程序运行的目录中，都应该包括一个且只有一个`CMakeLists.txt`文件

* 如下图，在文件夹 `openimage` 中，依次添加 `CMakeLists.txt`文件，和 `main.cpp` 文件  
![example](./picture/opencvproject/5.PNG "example")  

> **到此，一个简单的项目目录以及创建完毕**

```c++
OpencvTest
├─CMakeLists.txt  //定义项目的基本属性  
└─example
    ├─CMakeLists.txt //管理需要编译的子项目
    └─openimage
        └─CMakeLists.txt //管理当前子项目
        └─main.cpp
```

> **良好的项目目录结构，是写好程序的第一步。**

* 接下来，我们开始填空，这回，我们先填写各目录下的 `CMakeLists.txt`。

> **tips:** 在写路径的时候特别要注意 `/ (斜杆)`和 `\ (反斜杠)`，`\ (反斜杠)` 在编程语言里是转义字符，真正代表 `\` 这个字符是 `\\` 两个反斜杠。
比如在windows下表示一个路径，系统上写的是 `C:\1.bmp`，但是到了代码里,要么写成 C:\\\1.bmp  要么写成 C:/1.bmp。
`C:\1.bmp` 这样的写法，编译器会认为要将`1`这个字符转义，但实际上没有 `\1` 所代表的含义，于是会报错。
转义字符在学C/C++基础语法的时候有讲，可以再回过去细看一下。


* OpencvTest -> CMakeLists.txt

```cmake
# OpencvTest/CMakeLists.txt
cmake_minimum_required(VERSION 3.8)
project("OpencvTest" CXX)

# 如果没有定义环境变量OpenCV_DIR
# 就 set 变量 OpenCV_DIR 为 路径"D:/opencv/build"。
# 就 set 变量 CMAKE_PREFIX_PATH 为变量OpenCV_DIR。
if(NOT DEFINED ENV{OpenCV_DIR})
    # 含义是 将"D:/opencv/build" 赋值给 OpenCV_DIR
    set(OpenCV_DIR "D:/opencv/build")  
    # '${xxxx}' 这样的写法表示， 取xxxxx的值
    set(CMAKE_PREFIX_PATH ${OpenCV_DIR})
endif()

# 寻找包 寻找OpenCV包
# 寻找路径优先级由高到低为
# 由 CMAKE_PREFIX_PATH 定义的路径
# 由环境变量中 xxxxx_DIR 定义的路径
find_package(OpenCV REQUIRED ) 

# 包含包的头文件目录，以便在程序内部可以 ‘#include’
include_directories(${OpenCV_INCLUDE_DIRS}) 

# 输出对应信息
message(STATUS "Opnecv library status: ")
# 输出找到的包版本号
message(STATUS "> version: ${OpenCV_VERSION} ")
# 输出找到包的库名
message(STATUS ">libraries: ${OpenCV_LIBS} ")
# 输出找到包的头文件目录
message(STATUS "> include: ${OpenCV_INCLUDE_DIRS}  ")

# 添加子项目目录 example
add_subdirectory(example)

```

* OpencvTest -> example -> CMakeLists.txt

```cmake
# OpencvTest/example/CMakeLists.txt
# 添加子项目目录 openimage
add_subdirectory(openimage)
```

* OpencvTest -> example -> openimage -> CMakeLists.txt

```cmake
# OpencvTest/example/openimage/CMakeLists.txt

# 生成由正则表达式匹配的文件列表，文件列表存储到 SOURCE_FILES 
# 详情见 https://cmake.org/cmake/help/latest/command/file.html#glob
# ${CMAKE_CURRENT_SOURCE_DIR} 指当前CMakeLists.txt文件所在目录
# ${CMAKE_CURRENT_SOURCE_DIR}/*.cpp 就是当前目录下所有的 .cpp 文件
# * 是正则表达式中的通配符，匹配所有长短不一的字符
file(GLOB SOURCE_FILES 
    ${CMAKE_CURRENT_SOURCE_DIR}/*.cpp 
)

# 将 ${SOURCE_FILES} 的文件列表生成可执行文件 openimage.exe
add_executable(openimage 
    ${SOURCE_FILES}
)

# 将 ${OpenCV_LIBS} 的静态链接库，链接到 openimage.exe
# 这样才能使 opencv 的代码运行。
# 在 .h/.hpp 等头文件中只是声明了函数，
# 函数的具体实现方法都在 .lib 等静态链接库和 .dll 等动态链接库中，
# 所以需要链接 lib
target_link_libraries(openimage 
    ${OpenCV_LIBS}
)
```

* 如下图，双击打开文件 `main.cpp`, **手敲** 代码到文件中，并保存。**要熟练使用 ctrl+s 保存文件**

``` c++
#include <opencv2/core/core.hpp>
#include <opencv2/imgproc/imgproc.hpp>
#include <opencv2/highgui/highgui.hpp>

#include <iostream>

//定义图片路径, 根据读者的图片路径自行修改。
//这里我使用的是opencv官方给的一张苹果图片，在opencv文件夹下，具体路径如下。
std::string readimagepath = "D:/opencv/sources/samples/data/apple.jpg";

int main() 
{
    // cv::Mat 是 Matrix 的缩写。
    // 在数学上，一张图像就是一个矩阵，
    // 在大部分的图像处理算法中，都涉及矩阵运算。
    // cv::Mat 是opencv定义的基础类型
    cv::Mat src = cv::imread(readimagepath);
    // 判断是否正常加载了图片，如果不，则输出信息，并结束主函数
    if (!src.data) 
    {
        std::cout << "cannot load image ..." << std::endl;
        return -1;
    }
    // 命名一个窗口，该窗口根据图片大小自动调整大小
    cv::namedWindow("src img", cv::WINDOW_AUTOSIZE);
    // 显示图片
    cv::imshow("src img", src);
    cv::waitKey(0);
    return 0;
}

```

* 到此我们已经具备运行代码的所有条件了。
* 如下图，点击界面上方绿色按钮`选择启动项`中的下拉小按钮，选择`openimage.exe`。


* 然后就可以点击 `openimage.exe` 运行程序了，如下图
![refrsh](./picture/opencvproject/6.PNG "refrsh"){width=600}  

**tips:** 本小结我们重点在于CMake 的项目管理，对于以后的例程，都可以在`example` 目录下新建子项目，举一反三即可。
我们还学习了CMake 如何添加第三方库，对于初学者来说，官方提供了`xxxxConfig.cmake`文件的只需要添加环境变量 `xxxx_DIR` ，然后使用 `find_package` 语句即可。
而对于官方没有提供`xxxxConfig.cmake`文件的，我们需要抓住以下几点：

1. include 头文件目录
2. libs 链接库目录
3. lib 链接库文件名


```cmake
#这里的内容，实际上就是我们前文说的 Findxxxx.cmake 文件的内容

set(xxx_INCLUDE_DIRS "${xxx_ROOT_DIR}/include")

set(xxx_LINK_DIRS "${xxx_ROOT_DIR}/lib")

set(xxx_LIBS 
xxxxxxxxx.lib
)

# 告诉CMake 去这里找头文件
include_directories(${xxx_INCLUDE_DIRS}) 
# 告诉CMake 去这里找链接库
link_directories(${xxx_LINK_DIRS})
```

最后在编译时
```cmake
target_link_libraries(xxxx 
    ${xxx_LIBS}
)
```

到此本节教程结束。
祝同学们学业有成，幸福美满 :satisfied: