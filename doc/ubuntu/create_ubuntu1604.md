# Ubuntu

## 开启 root

#### 1. 解锁 root 用户
首先，确保 root 用户已经解锁并设置了密码。如果你还没有设置 root 密码，可以使用以下命令：
```
sudo passwd root
```
然后输入并确认新的 root 密码。  

#### 使用 LightDM  
编辑 LightDM 的配置文件
```
sudo nano /etc/lightdm/lightdm.conf.d/50-ubuntu.conf
```
修改为以下内容
```
[Seat:*]
allow-guest=false
greeter-session=lightdm-greeter
user-session=ubuntu
allow-guest=false
autologin-guest=false
autologin-user=root
autologin-user-timeout=0
autologin-session=ubuntu
```
保存并关闭文件

#### 修改 .profile
```
nano /root/.profile
```
最后行修改为以下内容
```
tty -s && mesg n || true
```

重启系统，可自动登录root