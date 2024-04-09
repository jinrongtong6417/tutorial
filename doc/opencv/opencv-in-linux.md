# Compile OpenCV In Linux

[OpenCV Releases](https://opencv.org/releases/)
[Tutorial Linux Install](https://docs.opencv.org/4.5.5/d7/d9f/tutorial_linux_install.html)  
## Install compiler and build tools
install cmake
```
sudo apt install -y cmake
```
install gcc
```
sudo apt install -y g++
```
install make
```
sudo apt install -y make
```
install wget and unzip
```
sudo apt install -y wget unzip
```

## Download sources

Download snapshot of repository using web browser or any download tool (~80-90Mb) and unpack it...
```
sudo wget -O opencv.zip https://codeload.github.com/opencv/opencv/zip/refs/tags/4.5.5
sudo unzip opencv.zip
sudo mv opencv-4.5.5 opencv
```
## Configure and build

Create build directory  
```
sudo mkdir -p build && cd build
```

Configure - generate build scripts for the preferred build system.  
For more configuration details, please refer to [Tutorial Config Reference](https://docs.opencv.org/4.5.5/db/d05/tutorial_config_reference.html).
```
sudo cmake ../opencv/
sudo cmake ../opencv/ -DBUILD_JAVA=OFF -DBUILD_opencv_python_bindings_generator=OFF
```
Build - run actual compilation process  
```
sudo make -j4
```
> **Note:**
>Configure process can download some files from the internet to satisfy library dependencies, connection failures can cause some of modules or functionalities to be turned off or behave differently. Refer to the OpenCV installation overview and OpenCV configuration options reference tutorials for details and full configuration options reference.
If you experience problems with the build process, try to clean or recreate the build directory. Changes in the configuration like disabling a dependency, modifying build scripts or switching sources to another branch are not handled very well and can result in broken workspace.
Make can run multiple compilation processes in parallel, -j<NUM> option means "run <NUM> jobs simultaneously". Ninja will automatically detect number of available processor cores and does not need -j option.

## Check build results  
After successful build you will find libraries in the build/lib directory and executables (test, samples, apps) in the build/bin directory:
```
ls bin
ls lib
```
CMake package files will be located in the build root:
```
ls OpenCVConfig*.cmake
ls OpenCVModules.cmake
```
## Install  
```
sudo make install   
```
## Package
```
sudo make package
```