# Install Qt In aarch64/arm64

下载 [qt online installer](https://download.qt.io/official_releases/online_installers/ "Index of /official_releases/online_installers (qt.io)")

- [ ]  qt-unified-windows-x64-online.exe
- [ ]  qt-unified-mac-x64-online.dmg
- [ ]  qt-unified-linux-x64-online.run
- [ ]  qt-unified-linux-arm64-online.run
```
# 选择对应平台的在线安装器下载
sudo wegt https://download.qt.io/official_releases/online_installers/xxxxxxxxxxx
```
赋予可执行权限
```
sudo chmod +x qt-unified-linux-arm64-online.run
```

执行安装程序
```
# VNC 启动的桌面终端，先执行
xhost +


# 需要在linux的桌面环境下的终端启动
sudo ./qt-unified-linux-arm64-online.run
```

使用国内镜像源在线安装Qt     qDPass(12MB/s)

在《STEP1》下载的“qt-unified-windows-x64-4.X.X-online.exe”目录进入CMD（最好是以管理员方式运行），然后运行下面的命令：

qt-unified-windows-x64-4.X.X-online.exe --mirror <https://mirror.nju.edu.cn/qt>

注意：版本号根据下载的文件会有所不同，请更改

更新Qt

cmd 进入QT安装目录, 然后运行以下命令

MaintenanceTool.exe --mirror <https://mirror.nju.edu.cn/qt>