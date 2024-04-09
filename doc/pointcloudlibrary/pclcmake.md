
# VS2022与PCL1.12.0的配置

***

## 1.PCL库的下载与安装

>下载PCL1.12.0安装包,包括ALLNOne和pbd两个包，下载地址在实验室网盘[PCL安装包](http://125.217.56.112/apps/files/files/84081?dir=/%E5%85%B1%E4%BA%AB%E5%AE%89%E8%A3%85%E5%8C%85/PCL1.12.0)。也可去[PCL官网]( https://github.com/PointCloudLibrary/pcl/releases)下载，如果你进不去官网或者在官网下载的速度极慢，见[教程](https://blog.csdn.net/weixin_51448470/article/details/133839213)  。

**<font size=5，font color="red">Step1</font>: 以管理员身份运行PCL-1.12.0-AllInOne-msvc2019-win64，随后每步按照图片操作即可。**
![alt text](1.png){width=500,height=350}

![alt text](2.png){width=500,height=350}

![alt text](3.png){width=500,height=350}

![alt text](4.png){width=500,height=350}

![alt text](5.png){width=500,height=350}

![alt text](6.png){width=500,height=350}

![alt text](7.png){width=500,height=350}
![alt text](8.png){width=500,height=350}

**<font size=5，font color="red">Step2</font>: 在控制面板找到``OpenNI 2.2 SDK for Window 64_bit``，通过控制面板删除掉它，如何删除见下图。因为它被默认安装到了C盘，而我们需要将其装在``D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\OpenNI2``下。**
![alt text](9.png){width=800}
![alt text](10.png){width=800}
![alt text](11.png){width=800}
**<font size=5，font color="red">Step3</font>:删除掉后，在``D:\Anzhuang\pcl\PCL 1.12.0\3rdParty\OpenNI2``找到``OpenNI-Windows-x64-2.2.msi``，然后双击它，进行安装，将其安装在``D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\OpenNI2``下。（我是安装好了，才会出现``Domcumentatio`` 、``Driver`` 这些文件夹）**
![alt text](12.png){width=800}
![alt text](13.png){width=500}
**<font size=5，font color="red">Step4</font>:解压最开始下载的那个压缩文件：``pcl-1.12.0-pdb-msvc2019-win64``，将得到的pdb文件全部复制到step1的安装目录\bin中，我的是：``D:\Anzhuang\PCL\PCL 1.12.0\bin``**
![alt text](14.png){width=800}
![alt text](15.png){width=800}
**至此PCL库的下载和安装完成，下面进行环境配置，环境配置分为两部分，分别是window环境配置及VS环境配置。**
## 2.Windows环境配置
**<font size=5，font color="red">Step1</font>:打开``此电脑---属性---高级系统设置---高级---环境变量---系统变量``。此时，我们可以看到PCL的根目录和OPENNI2的根目录已经添加到系统变量中，但有些还是需要我们自己手动添加。**
![alt text](16.png){width=800}
**<font size=5，font color="red">Step2</font>:需要我们自己手动配置的有以下六项，具体的配置方法见下图（不要复制我的进去，你要结合你的安装目录来）**
   > <D:\Anzhuang\PCL\PCL 1.12.0\bin>
    <D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\VTK\bin>
    <D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\FLANN\bin>
    <D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\OpenNI2\Redist>
    <D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\Qhull\bin>
    <D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\OpenNI2\Tools>


![alt text](17.png){width=800}
![alt text](18.png){width=500}
**点了浏览后，就可以去安装目录找想要配置的项，以``<D:\Anzhuang\PCL\PCL 1.12.0\bin>``为例子**
![alt text](19.png){width=500}
**重复这个过程，直至把上面提到的六项全部配置完，配置完后的图片如下图（只看红框里面的）：**
![alt text](20.png){width=500}
**至此，电脑环境配置结束，下面配置VS环境。**

## 3.VS环境配置（默认大家的VS2022已经安装）

**<font size=5，font color="red">Step1</font>: 配置包含目录：这里只提供``DEBUG×64``位模式下的环境配置。打开VS，新建一个C++项目，找到属性管理器，按照图片操作**
![alt text](21.png){width=700}
![alt text](22.png){width=700}
![alt text](23.png){width=500}
**需要我们自己手动配置的有以下八项,配置方法和上面windows环境配置的step2相同，配置后的结果见下图**
   > <D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\Boost\include\boost-1_76>
    <D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\Eigen\eigen3>
    <D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\FLANN\include>
    <D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\OpenNI2\Redist>
    <D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\Qhull\include>
    <D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\VTK\include\vtk-9.0>
    <D:\Anzhuang\PCL\PCL 1.12.0\include\pcl-1.12>
    <D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\OpenNI2\Include>

![alt text](24.png){width=500}
**<font size=5，font color="red">Step2</font>: 配置库目录：需要我们自己手动配置的有以下六项,配置方法和上面windows环境配置的step2相同，配置后的结果见下图**
   >  <D:\Anzhuang\PCL\PCL 1.12.0\lib>
     <D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\Boost\lib>
     <D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\FLANN\lib>
     <D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\Qhull\lib>
     <D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\VTK\lib>
     <D:\Anzhuang\PCL\PCL 1.12.0\3rdParty\OpenNI2\Lib>

![alt text](25.png){width=500}
**<font size=5，font color="red">Step3</font>:点击属性页中的链接器下面的输入，点击右侧的附加依赖项右侧的下拉菜单，选择编辑...,把下面的依赖项粘贴进去。(注：不要去粘贴别的教程的依赖项，每个PCL版本的依赖项有差异)**
![alt text](26.png){width=700}
<style>
<style>
pre {
  overflow-y: auto;
  max-height: 300px;
}
</style>




```css
OpenNI2.lib
vtkChartsCore-9.0d.lib
vtkCommonColor-9.0d.lib
vtkCommonComputationalGeometry-9.0d.lib
vtkCommonCore-9.0d.lib
vtkCommonDataModel-9.0d.lib
vtkCommonExecutionModel-9.0d.lib
vtkCommonMath-9.0d.lib
vtkCommonMisc-9.0d.lib
vtkCommonSystem-9.0d.lib
vtkCommonTransforms-9.0d.lib
vtkDICOMParser-9.0d.lib
vtkDomainsChemistry-9.0d.lib
vtkDomainsChemistryOpenGL2-9.0d.lib
vtkdoubleconversion-9.0d.lib
vtkexodusII-9.0d.lib
vtkexpat-9.0d.lib
vtkFiltersAMR-9.0d.lib
vtkFiltersCore-9.0d.lib
vtkFiltersExtraction-9.0d.lib
vtkFiltersFlowPaths-9.0d.lib
vtkFiltersGeneral-9.0d.lib
vtkFiltersGeneric-9.0d.lib
vtkFiltersGeometry-9.0d.lib
vtkFiltersHybrid-9.0d.lib
vtkFiltersHyperTree-9.0d.lib
vtkFiltersImaging-9.0d.lib
vtkFiltersModeling-9.0d.lib
vtkFiltersParallel-9.0d.lib
vtkFiltersParallelImaging-9.0d.lib
vtkFiltersPoints-9.0d.lib
vtkFiltersProgrammable-9.0d.lib
vtkFiltersSelection-9.0d.lib
vtkFiltersSMP-9.0d.lib
vtkFiltersSources-9.0d.lib
vtkFiltersStatistics-9.0d.lib
vtkFiltersTexture-9.0d.lib
vtkFiltersTopology-9.0d.lib
vtkFiltersVerdict-9.0d.lib
vtkfreetype-9.0d.lib
vtkGeovisCore-9.0d.lib
vtkgl2ps-9.0d.lib
vtkglew-9.0d.lib
vtkhdf5-9.0d.lib
vtkhdf5_hl-9.0d.lib
vtkImagingColor-9.0d.lib
vtkImagingColor-9.0.lib
vtkImagingCore-9.0d.lib
vtkImagingCore-9.0.lib
vtkImagingFourier-9.0d.lib
vtkImagingFourier-9.0.lib
vtkImagingGeneral-9.0d.lib
vtkImagingGeneral-9.0.lib
vtkImagingHybrid-9.0d.lib
vtkImagingHybrid-9.0.lib
vtkImagingMath-9.0d.lib
vtkImagingMath-9.0.lib
vtkImagingMorphological-9.0d.lib
vtkImagingMorphological-9.0.lib
vtkImagingSources-9.0d.lib
vtkImagingSources-9.0.lib
vtkImagingStatistics-9.0d.lib
vtkImagingStatistics-9.0.lib
vtkImagingStencil-9.0d.lib
vtkImagingStencil-9.0.lib
vtkInfovisCore-9.0d.lib
vtkInfovisLayout-9.0d.lib
vtkInteractionImage-9.0d.lib
vtkInteractionStyle-9.0d.lib
vtkInteractionWidgets-9.0d.lib
vtkIOAMR-9.0d.lib
vtkIOAsynchronous-9.0d.lib
vtkIOCityGML-9.0d.lib
vtkIOCore-9.0d.lib
vtkIOEnSight-9.0d.lib
vtkIOExodus-9.0d.lib
vtkIOExport-9.0d.lib
vtkIOExportGL2PS-9.0d.lib
vtkIOExportPDF-9.0d.lib
vtkIOGeometry-9.0d.lib
vtkIOImage-9.0d.lib
vtkIOImport-9.0d.lib
vtkIOInfovis-9.0d.lib
vtkIOLegacy-9.0d.lib
vtkIOLSDyna-9.0d.lib
vtkIOMINC-9.0d.lib
vtkIOMovie-9.0d.lib
vtkIONetCDF-9.0d.lib
vtkIOParallel-9.0d.lib
vtkIOParallelXML-9.0d.lib
vtkIOPLY-9.0d.lib
vtkIOSegY-9.0d.lib
vtkIOSQL-9.0d.lib
vtkIOTecplotTable-9.0d.lib
vtkIOVeraOut-9.0d.lib
vtkIOVideo-9.0d.lib
vtkIOXML-9.0d.lib
vtkIOXMLParser-9.0d.lib
vtkjpeg-9.0d.lib
vtkjsoncpp-9.0d.lib
vtklibharu-9.0d.lib
vtklibxml2-9.0d.lib
vtklz4-9.0d.lib
vtklzma-9.0d.lib
vtkmetaio-9.0d.lib
vtkNetCDF-9.0d.lib
vtkogg-9.0d.lib
vtkParallelCore-9.0d.lib
vtkpng-9.0d.lib
vtkpugixml-9.0d.lib
vtkRenderingAnnotation-9.0d.lib
vtkRenderingContext2D-9.0d.lib
vtkRenderingContextOpenGL2-9.0d.lib
vtkRenderingCore-9.0d.lib
vtkRenderingFreeType-9.0d.lib
vtkRenderingGL2PSOpenGL2-9.0d.lib
vtkRenderingImage-9.0d.lib
vtkRenderingLabel-9.0d.lib
vtkRenderingLOD-9.0d.lib
vtkRenderingOpenGL2-9.0d.lib
vtkRenderingVolume-9.0d.lib
vtkRenderingVolumeOpenGL2-9.0d.lib
vtksqlite-9.0d.lib
vtksys-9.0d.lib
vtktheora-9.0d.lib
vtktiff-9.0d.lib
vtkverdict-9.0d.lib
vtkViewsContext2D-9.0d.lib
vtkViewsCore-9.0d.lib
vtkViewsInfovis-9.0d.lib
vtkzlib-9.0d.lib
pcl_commond.lib
pcl_featuresd.lib
pcl_filtersd.lib
pcl_iod.lib
pcl_io_plyd.lib
pcl_kdtreed.lib
pcl_keypointsd.lib
pcl_mld.lib
pcl_octreed.lib
pcl_outofcored.lib
pcl_peopled.lib
pcl_recognitiond.lib
pcl_registrationd.lib
pcl_sample_consensusd.lib
pcl_searchd.lib
pcl_segmentationd.lib
pcl_stereod.lib
pcl_surfaced.lib
pcl_trackingd.lib
pcl_visualizationd.lib
```
**<font size=5，font color="red">Step4</font>:点击属性页中的C/C++下的预处理器，点击右侧的预处理器定义右侧的下拉菜单，选择编辑...添加下面这两条定义**
```
_SCL_SECURE_NO_WARNIINGS
_CRT_SECURE_NO_WARNIINGS
```

![alt text](27.png){width=700}
![alt text](28.png){width=500}

**至此，全部配置过程结束，接下来就用下面的代码来验证你安装的是否正确！**


<style>
pre {
  overflow-y: auto;
  max-height: 300px;
}
</style>
```
#include <iostream>
#include <pcl/point_cloud.h>
#include <pcl/kdtree/kdtree_flann.h>
#include <pcl/io/pcd_io.h>
#include <pcl/visualization/cloud_viewer.h>

int main(int argc, char** argv)
{
	srand(time(NULL));						//用系统时间初始化随机种子
	pcl::PointCloud<pcl::PointXYZ>::Ptr cloud(new pcl::PointCloud<pcl::PointXYZ>);
	//点云生成
	cloud->width = 1000;					//点云数量
	cloud->height = 1;						//表示点云为无序点云
	cloud->points.resize(cloud->width * cloud->height);
	for (size_t i = 0; i < cloud->points.size(); ++i)
	{
		cloud->points[i].x = 1024.0f * rand() / (RAND_MAX + 1.0f);
		cloud->points[i].y = 1024.0f * rand() / (RAND_MAX + 1.0f);
		cloud->points[i].z = 1024.0f * rand() / (RAND_MAX + 1.0f);
	}
	pcl::KdTreeFLANN<pcl::PointXYZ>kdtree;	//创建K-D Tree 对象
	kdtree.setInputCloud(cloud);			//设置搜索空间
	pcl::PointXYZ searchPoint;				//定义查询点，并赋随机值
	searchPoint.x = 1024.0f * rand() / (RAND_MAX + 1.0f);
	searchPoint.y = 1024.0f * rand() / (RAND_MAX + 1.0f);
	searchPoint.z = 1024.0f * rand() / (RAND_MAX + 1.0f);
	// k近邻搜索
	int K = 10;
	std::vector<int>pointIdxNKNSearch(K);			//存储查询点近邻索引
	std::vector<float>pointNKNSquaredDistance(K);	//存储近邻点对应平方距离
	std::cout << "K nearest neighbor search at ("
		<< searchPoint.x
		<< " " << searchPoint.y
		<< " " << searchPoint.z
		<< ") with K=" << K << std::endl;
	if (kdtree.nearestKSearch(searchPoint, K, pointIdxNKNSearch, pointNKNSquaredDistance) > 0)	//执行K近邻搜索
	{
		for (size_t i = 0; i < pointIdxNKNSearch.size(); ++i)
			std::cout << "    " << cloud->points[pointIdxNKNSearch[i]].x
			<< " " << cloud->points[pointIdxNKNSearch[i]].y
			<< " " << cloud->points[pointIdxNKNSearch[i]].z
			<< " (squared distance: " << pointNKNSquaredDistance[i] << ")" << std::endl;
	}
	// 在半径r内搜索近邻
	std::vector<int> pointIdxRadiusSearch;
	std::vector<float> pointRadiusSquaredDistance;
	float radius = 156;
	std::cout << "Neighbors within radius search at (" << searchPoint.x
		<< " " << searchPoint.y
		<< " " << searchPoint.z
		<< ") with radius=" << radius << std::endl;
	if (kdtree.radiusSearch(searchPoint, radius, pointIdxRadiusSearch, pointRadiusSquaredDistance) > 0)
	{
		for (size_t i = 0; i < pointIdxRadiusSearch.size(); ++i)
			std::cout << "    " << cloud->points[pointIdxRadiusSearch[i]].x
			<< " " << cloud->points[pointIdxRadiusSearch[i]].y
			<< " " << cloud->points[pointIdxRadiusSearch[i]].z
			<< " (squared distance: " << pointRadiusSquaredDistance[i] << ")" << std::endl;
	}

	pcl::io::savePCDFileASCII("1.pcd", *cloud);	//保存点云

	std::cerr << "Saved " << cloud->points.size() << " data points to 1.pcd." << std::endl;	//输出保存点的个数

	//输出保存点的坐标
	for (size_t i = 0; i < cloud->points.size(); ++i)
		std::cerr << "    " << cloud->points[i].x << " " << cloud->points[i].y << " " << cloud->points[i].z << std::endl;
	//可视化生成点云
	pcl::visualization::CloudViewer viewer("Cloud Viewer");
	viewer.showCloud(cloud);
	while (!viewer.wasStopped())
	{

	}
	return 0;
}
```


**将其粘贴-复制至VS中，运行程序，如果你能看到下图，那么恭喜你，配置成功！**
![alt text](29.png){width=1000}   
**你可能运行后看到的是一个坐标系，拖动滚轮把坐标系缩小，就会出现点云了！**





---
**<font size=4，font color="red">Q</font>:难道每写一份新代码都要像上面那样配置吗？**
**<font size=4，font color="red">A</font>:是，每写一份新代码都要把“VS环境配置”这一部分重新配置，不过可以通过配置属性表的方式来减少配置步骤，见下：**
**<font size=3，font color="red">Step1</font>:新建一个项目，添加新项目属性表，具体操作见图**
![alt text](bbf205f157455e14d4b772cae54934e.png){width=500}
![alt text](image-1.png){width=700}
**<font size=3，font color="red">Step2</font>:双击“配置好的PCL属性表”<font size=3，font color="blue">重复上面第三大部分“VS环境配置”Step1-Step4</font>，开始配置PCL属性表，具体操作见图（重复的第三大部分的截图就不放了）**
![alt text](image-3.png){width=500}
**<font size=3，font color="red">Step3</font>:上一步完成后，PCL属性表就配置好了，也保存好了，这下新每新写一份代码，每次只需按照下图这样把刚才配置好的属性表添加进去即可。**
![alt text](<屏幕截图 2024-04-03 215831.png>){width=500}

---
**写到最后：这篇教程除了教大家如何配置之外，还重要的是提供一个关于配置PCL的交流平台，大家可以把大家在配置过程中遇到的问题、原因、及解决方法留言在下方，方便后来者。**

