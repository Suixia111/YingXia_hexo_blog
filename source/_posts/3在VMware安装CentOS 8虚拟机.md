---
title: 在VMware安装CentOS 8虚拟机
data: 2025-7-29
tags: 
  -虚拟机相关
categories: VMware
---



# 在VMware安装CentOS 8虚拟机

## 1 获取镜像

使用清华开源镜像站的ios，boot.ios是网络安装镜像，需要开机后自行下载资源，dvdi.ios是标准安装

我使用的dvdi.ios

[Index of /centos-vault/8.5.2111/isos/x86_64/ | 清华大学开源软件镜像站 | Tsinghua Open Source Mirror](https://mirrors.tuna.tsinghua.edu.cn/centos-vault/8.5.2111/isos/x86_64/)

![image-20250729111229781](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291854982.png)

## 2 在VMware新建虚拟机

新建虚拟机按照官方推荐点到最后安装完毕

在VMware左上角文件 -> 新建虚拟机

![image-20250729192335840](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291923912.png)

导向选择高级

![image-20250729192418986](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291924024.png)

选择系统

![image-20250729192507856](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291925914.png)

后续默认下一步到开启虚拟机，记得选择镜像

## 3 开机后的配置

也是默认下一步到

修改Host Name后，开启网络

![image-20250729193131141](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291931215.png)

配置root用户密码，下一步

![image-20250729193156622](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291931764.png)

在所有内容加载完毕后，需要同意协议，点击我接受后下一步

![image-20250729202414441](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507292024501.png)

会出现登录页面，使用创建的用户和密码登录

## 3 因为后续要进行测试，需要修改系统的部分设置

先su root输入密码进入管理员模式

### 3.1 **关闭防火墙**

```bash
# 查看防火墙状态
systemctl status firewalld
# 需要先暂时关闭防火墙
systemctl stop firewalld
# 禁用防火墙
systemctl disable firewalld
```

![image-20250729204128555](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507292041604.png)

### 3.2 **设置SElinux**

```bash
vim /etc/selinux/config
```

点击i进入编辑模式，修改以下内容

```bash
SELINUX=enforcing #将规则由严格更改成标准，禁止
                   允许并且记录
SELINUX=permissive
```

点击esc退出编辑模式，:wq或者shift+z+z保存退出

![image-20250729204322091](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507292043129.png)

### 3.3 **关闭虚拟网卡**

```bash
# 查看网卡状态
systemctl status libvirtd
# 关闭虚拟网卡
systemctl disable libvirtd
# 确认网卡状态（virbr0应消失）
ip link show
```

![image-20250729204635134](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507292046173.png)

*为什么要关闭虚拟网卡？*

*为了解决网络连接问题或者提高电脑性能*

*虚拟网卡是一种虚拟设备，它可以模拟出多个网卡，使得电脑可以同时连接多个网络*

*但虚拟网卡也会占用一定的系统资源，影响电脑性能*

*因此，关闭虚拟网卡可以释放这些资源，提高电脑的运行效率*

### 3.4 **换源**

```bash
# 备份原有源配置
mkdir /etc/yum.repos.d/backup
mv /etc/yum.repos.d/*.repo /etc/yum.repos.d/backup/

# 下载国内yum源文件
curl -o /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-8.repo
# 更新下载yum源地址
sed -i -e "s|mirrors.cloud.aliyuncs.com|mirrors.aliyun.com|g " /etc/yum.repos.d/CentOS-*
sed -i -e "s|releasever|releasever-stream|g" /etc/yum.repos.d/CentOS-*

# 清理并重建缓存
yum clean all
yum makecach

# 验证源是否生效应显示阿里云源仓库信息
yum repolist  
```

## 4 换桌面环境

安装桌面环境，从服务器版变为桌面版

```bash
# 安装 GNOME 桌面
sudo yum groupinstall "GNOME"
# 设置默认启动到图形界面
sudo systemctl set-default graphical.target
# 启动图形界面
sudo systemctl start graphical.target
```

卸载桌面环境，从桌面版变为服务器版

```bash
# 卸载 GNOME 桌面
sudo yum groupremove "GNOME"
# 设置默认为命令行模式
sudo systemctl set-default multi-user.target
```

## 5 拍摄快照
