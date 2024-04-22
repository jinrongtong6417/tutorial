# 小投影仪程序环境配置
- 编写日期：2024.04.19

## Environment
* Visual Studio 2022
* OpenCV = 4.7.0
* PCL = 1.13.1
* MV_SDK_x64_v2.7

----
## 1. MFC

* 左键点击win图标，搜索`Visual Studio Installer`: 
![installopen](./pic/1.jpg "installopen")

* 打开`Visual Studio Installer`，点击`修改`：![installmodify](./pic/2.jpg "installmodify")

* 在`使用C++的桌面开发`中勾选`适用于...C++MFC`，然后点击`修改`，等待软件安装完毕。
![installMFC](./pic/4.jpg "installMFC")

## 2. 环境配置
### 2.1 所需软件和库
* Visual Studio 2022安装过程详见[VS2022](https://git-robotlab.cpolar.cn/document/tutorial/-/blob/main/doc/visualstudio/installvs.md)
* OpenCV安装教程详见[OpenCV](https://git-robotlab.cpolar.cn/document/tutorial/-/blob/main/doc/opencv/configureopencv.md)。
* PCL点云库安装教程详见[PCL](https://git-robotlab.cpolar.cn/document/tutorial/-/blob/main/doc/pointcloudlibrary/pclcmake.md)。
* MV-E Camera [Download](http://www.xamv.com/sdkrjqdb-1.html)。
* 投影仪SDK

### 2.2 软件环境  
#### 2.2.1 属性表
># <span style="color:red">所需配置的属性表均为Release，注意区别</span>

如果是其他版本请查找自己对应版本的配置过程，不过总体过程大差不差。
>* 配置`OpenCV属性表`可参考[OpenCV属性表](https://blog.csdn.net/u013096791/article/details/129467253)。
>* 配置`PCL属性表`参考[PCL属性表](https://blog.csdn.net/qq_37967853/article/details/133743229),也可参考[PCL属性表](https://blog.csdn.net/Scarlett2025/article/details/131084940)。  
>如图：![props](./pic/5.jpg "props")  
配置release和debug环境的区别仅为lib不一样：  
在opencv中：release的附加依赖项为opencv_world470.lib,而debug的附加依赖项为opencv_world470d.lib  
在pcl中：release和debug 的附加依赖项差的有点多，现给出release下的PCL1.13.1的附加依赖项：
```css
pcl_common.lib;
pcl_features.lib;
pcl_filters.lib;
pcl_io_ply.lib;
pcl_io.lib;
pcl_kdtree.lib;
pcl_keypoints.lib;
pcl_ml.lib;
pcl_octree.lib;
pcl_outofcore.lib;
pcl_people.lib;
pcl_recognition.lib;
pcl_registration.lib;
pcl_sample_consensus.lib;
pcl_search.lib;
pcl_segmentation.lib;
pcl_stereo.lib;
pcl_surface.lib;
pcl_tracking.lib;
pcl_visualization.lib;
libboost_atomic-vc143-mt-x64-1_82.lib;
libboost_bzip2-vc143-mt-x64-1_82.lib;
libboost_chrono-vc143-mt-x64-1_82.lib;
libboost_container-vc143-mt-x64-1_82.lib;
libboost_context-vc143-mt-x64-1_82.lib;
libboost_coroutine-vc143-mt-x64-1_82.lib;
libboost_date_time-vc143-mt-x64-1_82.lib;
libboost_exception-vc143-mt-x64-1_82.lib;
libboost_fiber-vc143-mt-x64-1_82.lib;
libboost_filesystem-vc143-mt-x64-1_82.lib;
libboost_graph-vc143-mt-x64-1_82.lib;
libboost_graph_parallel-vc143-mt-x64-1_82.lib;
libboost_iostreams-vc143-mt-x64-1_82.lib;
libboost_locale-vc143-mt-x64-1_82.lib;
libboost_log-vc143-mt-x64-1_82.lib;
libboost_log_setup-vc143-mt-x64-1_82.lib;
libboost_math_c99-vc143-mt-x64-1_82.lib;
libboost_math_c99f-vc143-mt-x64-1_82.lib;
libboost_math_c99l-vc143-mt-x64-1_82.lib;
libboost_math_tr1-vc143-mt-x64-1_82.lib;
libboost_math_tr1f-vc143-mt-x64-1_82.lib;
libboost_math_tr1l-vc143-mt-x64-1_82.lib;
libboost_mpi-vc143-mt-x64-1_82.lib;
libboost_numpy310-vc143-mt-x64-1_82.lib;
libboost_prg_exec_monitor-vc143-mt-x64-1_82.lib;
libboost_program_options-vc143-mt-x64-1_82.lib;
libboost_python310-vc143-mt-x64-1_82.lib;
libboost_random-vc143-mt-x64-1_82.lib;
libboost_regex-vc143-mt-x64-1_82.lib;
libboost_serialization-vc143-mt-x64-1_82.lib;
libboost_system-vc143-mt-x64-1_82.lib;
libboost_test_exec_monitor-vc143-mt-x64-1_82.lib;
libboost_thread-vc143-mt-x64-1_82.lib;
libboost_timer-vc143-mt-x64-1_82.lib;
libboost_type_erasure-vc143-mt-x64-1_82.lib;
libboost_unit_test_framework-vc143-mt-x64-1_82.lib;
libboost_wave-vc143-mt-x64-1_82.lib;
libboost_wserialization-vc143-mt-x64-1_82.lib;
libboost_zlib-vc143-mt-x64-1_82.lib;
vtkcgns-9.2.lib;
vtkChartsCore-9.2.lib;
vtkCommonColor-9.2.lib;
vtkCommonComputationalGeometry-9.2.lib;
vtkCommonCore-9.2.lib;
vtkCommonDataModel-9.2.lib;
vtkCommonExecutionModel-9.2.lib;
vtkCommonMath-9.2.lib;
vtkCommonMisc-9.2.lib;
vtkCommonSystem-9.2.lib;
vtkCommonTransforms-9.2.lib;
vtkDICOMParser-9.2.lib;
vtkDomainsChemistry-9.2.lib;
vtkDomainsChemistryOpenGL2-9.2.lib;
vtkdoubleconversion-9.2.lib;
vtkexodusII-9.2.lib;
vtkexpat-9.2.lib;
vtkFiltersAMR-9.2.lib;
vtkFiltersCore-9.2.lib;
vtkFiltersExtraction-9.2.lib;
vtkFiltersFlowPaths-9.2.lib;
vtkFiltersGeneral-9.2.lib;
vtkFiltersGeneric-9.2.lib;
vtkFiltersGeometry-9.2.lib;
vtkFiltersHybrid-9.2.lib;
vtkFiltersHyperTree-9.2.lib;
vtkFiltersImaging-9.2.lib;
vtkFiltersModeling-9.2.lib;
vtkFiltersParallel-9.2.lib;
vtkFiltersParallelImaging-9.2.lib;
vtkFiltersPoints-9.2.lib;
vtkFiltersProgrammable-9.2.lib;
vtkFiltersSelection-9.2.lib;
vtkFiltersSMP-9.2.lib;
vtkFiltersSources-9.2.lib;
vtkFiltersStatistics-9.2.lib;
vtkFiltersTexture-9.2.lib;
vtkFiltersTopology-9.2.lib;
vtkFiltersVerdict-9.2.lib;
vtkfmt-9.2.lib;
vtkfreetype-9.2.lib;
vtkGeovisCore-9.2.lib;
vtkgl2ps-9.2.lib;
vtkglew-9.2.lib;
vtkhdf5-9.2.lib;
vtkhdf5_hl-9.2.lib;
vtkImagingColor-9.2.lib;
vtkImagingCore-9.2.lib;
vtkImagingFourier-9.2.lib;
vtkImagingGeneral-9.2.lib;
vtkImagingHybrid-9.2.lib;
vtkImagingMath-9.2.lib;
vtkImagingMorphological-9.2.lib;
vtkImagingSources-9.2.lib;
vtkImagingStatistics-9.2.lib;
vtkImagingStencil-9.2.lib;
vtkInfovisCore-9.2.lib;
vtkInfovisLayout-9.2.lib;
vtkInteractionImage-9.2.lib;
vtkInteractionStyle-9.2.lib;
vtkInteractionWidgets-9.2.lib;
vtkIOAMR-9.2.lib;
vtkIOAsynchronous-9.2.lib;
vtkIOCesium3DTiles-9.2.lib;
vtkIOCGNSReader-9.2.lib;
vtkIOChemistry-9.2.lib;
vtkIOCityGML-9.2.lib;
vtkIOCONVERGECFD-9.2.lib;
vtkIOCore-9.2.lib;
vtkIOEnSight-9.2.lib;
vtkIOExodus-9.2.lib;
vtkIOExport-9.2.lib;
vtkIOExportGL2PS-9.2.lib;
vtkIOExportPDF-9.2.lib;
vtkIOGeometry-9.2.lib;
vtkIOHDF-9.2.lib;
vtkIOImage-9.2.lib;
vtkIOImport-9.2.lib;
vtkIOInfovis-9.2.lib;
vtkIOIOSS-9.2.lib;
vtkIOLegacy-9.2.lib;
vtkIOLSDyna-9.2.lib;
vtkIOMINC-9.2.lib;
vtkIOMotionFX-9.2.lib;
vtkIOMovie-9.2.lib;
vtkIONetCDF-9.2.lib;
vtkIOOggTheora-9.2.lib;
vtkIOParallel-9.2.lib;
vtkIOParallelXML-9.2.lib;
vtkIOPLY-9.2.lib;
vtkIOSegY-9.2.lib;
vtkIOSQL-9.2.lib;
vtkioss-9.2.lib;
vtkIOTecplotTable-9.2.lib;
vtkIOVeraOut-9.2.lib;
vtkIOVideo-9.2.lib;
vtkIOXML-9.2.lib;
vtkIOXMLParser-9.2.lib;
vtkjpeg-9.2.lib;
vtkjsoncpp-9.2.lib;
vtkkissfft-9.2.lib;
vtklibharu-9.2.lib;
vtklibproj-9.2.lib;
vtklibxml2-9.2.lib;
vtkloguru-9.2.lib;
vtklz4-9.2.lib;
vtklzma-9.2.lib;
vtkmetaio-9.2.lib;
vtknetcdf-9.2.lib;
vtkogg-9.2.lib;
vtkParallelCore-9.2.lib;
vtkParallelDIY-9.2.lib;
vtkpng-9.2.lib;
vtkpugixml-9.2.lib;
vtkRenderingAnnotation-9.2.lib;
vtkRenderingContext2D-9.2.lib;
vtkRenderingContextOpenGL2-9.2.lib;
vtkRenderingCore-9.2.lib;
vtkRenderingFreeType-9.2.lib;
vtkRenderingGL2PSOpenGL2-9.2.lib;
vtkRenderingHyperTreeGrid-9.2.lib;
vtkRenderingImage-9.2.lib;
vtkRenderingLabel-9.2.lib;
vtkRenderingLICOpenGL2-9.2.lib;
vtkRenderingLOD-9.2.lib;
vtkRenderingOpenGL2-9.2.lib;
vtkRenderingSceneGraph-9.2.lib;
vtkRenderingUI-9.2.lib;
vtkRenderingVolume-9.2.lib;
vtkRenderingVolumeOpenGL2-9.2.lib;
vtkRenderingVtkJS-9.2.lib;
vtksqlite-9.2.lib;
vtksys-9.2.lib;
vtkTestingRendering-9.2.lib;
vtktheora-9.2.lib;
vtktiff-9.2.lib;
vtkverdict-9.2.lib;
vtkViewsContext2D-9.2.lib;
vtkViewsCore-9.2.lib;
vtkViewsInfovis-9.2.lib;
vtkWrappingTools-9.2.lib;
vtkzlib-9.2.lib;
flann.lib;
flann_cpp.lib;
flann_cpp_s.lib;
flann_s.lib;
OpenNI2.lib;
qhullcpp.lib;
qhullstatic.lib;
qhullstatic_r.lib;
qhull_r.lib;
```

  



----
#### 2.2.2 配置小投影仪程序环境
打开小投影仪程序`Exercise01`：在`属性管理器`界面中右键`Release|x64`,点击`添加现有属性表`，将之前保存的属性表`opencv_release.props`和`pcl_release.props`添加进去,如图：![属性管理器](./pic/6.jpg "属性管理器")


#### 2.2.3 相机SDK和投影仪SDK
在项目`Exercise01`的`解决方案资源管理器`视图中，右键`Exercise01`,单击`属性`

单击`VC++目录`，在`包含目录`中添加Include目录，如图![解决方案资源管理器](./pic/8.jpg "解决方案资源管理器")    

 <span style="color:red">路径切勿照抄，根据自己安装位置来</span>  

投影仪:`D:\A-研究生周目标\!小型化项目\TJ 60 硬触发关机资料\Windows C++开发库及Demo源码 VC++ 2015编译\TJSTProjectorApiDemoMFC 通用接口sdk\TJSTProjectorApiSDK\Include`  
相机:`D:\E_EM\SDK\SDK\include`  
如图：![包含目录](./pic/9.jpg "包含目录")  
  
在`VC++目录`，在`库目录`中添加Lib目录  
投影仪:`D:\A-研究生周目标\!小型化项目\TJ 60 硬触发关机资料\Windows C++开发库及Demo源码 VC++ 2015编译\TJSTProjectorApiDemoMFC 通用接口sdk\TJSTProjectorApiSDK\Lib`  
相机:`D:\E_EM\SDK\SDK\lib`
如图：![库目录](./pic/10.jpg "库目录")  

在`连接器`->`常规`->`附加库目录`添加bin目录
如图：![附加库目录](./pic/11.jpg "附加库目录")   
  
在`连接器`->`常规`->`附加依赖项`添加以下：
```css
MVGigE.lib 
MVCamProptySheet.lib
MVTickDlg.lib
TJSTProjectorApi.lib
```
如图：![附加依赖项](./pic/12.jpg "附加依赖项")   

* ### <span style="color:red">完成这些后记得确认保存</span>
 
单击本地`Windows调试器`即可运行程序
如图：![运行](./pic/14.jpg "运行")  
  

----
* ### 若出现属性表找不到，是因为程序之前已经包含过属性表，该属性表的路径找不到导致报错，解决方法如下：
右键`Exercise01`->`在文件资源管理器中打开文件夹`
如图：  
![打开文件](./pic/15.jpg "打开文件")  
找到`Exercise01.vcxproj`文件并`以记事本打开`，  
![记事本打开](./pic/16.jpg "记事本打开")  
找到以下这两句话，这是属性表目录地址，将其分别改为自己配置好的opencv和pcl的属性表的地址即可。
![修改](./pic/13.jpg "修改")  