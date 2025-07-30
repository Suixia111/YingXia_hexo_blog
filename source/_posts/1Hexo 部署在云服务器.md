---
title: Hexo 部署在云服务器
data: 2025-7-28
tags: 
  -博客心得
categories: Hexo相关
---

# Hexo 部署在云服务器

## 1 本地环境配置

### 1.1  安装Node.js和Git

![image-20250728105440634](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291842187.png)

![image-20250728105444666](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291842981.png)

### 1.2 安装Hexo

#### 1.2.1  新建文件夹存储个人博客（可能会提示npm版本低，需要在命令行更新后重新尝试）

![image-20250728105556479](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291843903.png)

#### 1.2.2    创建项目，安装Hexo项目所需的依赖项

![image-20250728105615144](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291843410.png)

## 2    服务器环境准备

### 2.1    安装Nginx

#### 2.1.1 确保系统软件包列表

```bash
# 确保系统软件包是最新的
sudo apt update
# 升级系统以应用最新的安全更新和功能改进
sudo apt upgrade
# 需要安装一些依赖项，确保Nginx能够正常运行
sudo apt install -y curl gnupg2 ca-certificates lsb-release
```

#### 2.1.2 使用apt安装Nginx

```bash
# 安装Nginx
sudo apt install -y nginx
# 查看是否已正常安装
nginx -v
# 下载并安装Nginx及其相关组件，-y选项表示在安装过程中不询问任何确认，直接进行安装
sudo systemctl start nginx
# 安装完成后，启动Nginx服
sudo systemctl enable nginx
# 确保Nginx在系统启动时自动启动
sudo systemctl enable nginx
```

#### 2.1.3 开放端口尝试外部访问

先检查一边配置有没有问题

```bash
# 找到nginx安装目录的同时查看配置文件是否有问题
nginx -t
```

如图下就是配置问价没有问题

![image-20250728133237350](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291845219.png)

查看nginx进程

```
ps -ef | grep nginx
```

如下图就是三个进程启动成功

![image-20250728133726044](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291845464.png)

在云服务器管理配置安全组规则

![image-20250728134552803](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291846798.png)

访问成功

![image-20250728134615070](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291846233.png)

### 2.2 建立Git仓库

```
# 安装git服务
apt-get install git nginx -y
# 建立文件路径
mkdir /var/git
# 修改权限
chown -R $USER:$USER /var/git
chmod -R 755 /var/git
# 创建远程GIT仓库
cd /var/git
git init --bare Hexo.git
```

### 2.3 配置Nginx托管目录

```bash
# 创建目录并修改目录所有权和权限
mkdir -p /var/www/hexo
chown -R www-data:www-data /var/www/hexo
chmod -R 755 /var/www/hexo
# 修改nginx的default文件指向/var/www/hexo目录
vim /etc/nginx/sites-available/default
```

点击i进入编辑模式，找到server字段中的root，修改root的指向，按esc退出编辑模式。shift+z+z保存退出vim编辑器

![image-20250728141121722](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291846212.png)

### 2.4 Git 钩子

```bash
# 创建钩子文件
vim /var/git/Hexo.git/hooks/post-receive
# 加入内容
#!/bin/bash
TARGET="/var/www/hexo"
LOG="/var/log/hexo-deploy.log"

echo "--- 部署开始 $(date) ---" >> $LOG

while read oldrev newrev ref
do
  branch=$(git rev-parse --symbolic --abbrev-ref $ref)
  echo "收到推送: $ref → 分支: $branch" >> $LOG
  
  if [ "$branch" = "main" ]; then
    echo "检出 main 分支到 $TARGET" >> $LOG
    git --work-tree=$TARGET checkout -f main
    echo "✅ 网站已更新" >> $LOG
  else
    echo "跳过: 仅部署 main 分支" >> $LOG
  fi
done

echo "--- 部署完成 $(date) ---\n" >> $LOG
# 保存后，赋予可执行权限
chmod +x /var/git/Hexo.git/hooks/post-receive
```

### 2.5 使用Git部署本地Hexo到远端服务器

将服务器地址添加到受信任的站点，在本地C:\Windows\System32\drivers\etc\hosts，用记事本打开后添加服务器的地址

![image-20250728152436257](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291847753.png)

编辑本地站点配置文件_config.yml` , 将 url 改成`https://{云服务器IP}/

![image-20250728152014668](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291847129.png)

将 deploy 目标改为 `{服务器用户名}@{服务IP}:/var/repo/ganahBlog.git`

![image-20250728152107126](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291847119.png)

安装插件，hexo-deployer-git 和 hexo-server

```bash
# 用于将 Hexo 生成的静态文件推送到指定的 Git 仓库
npm install hexo-deployer-git --save
# 用于在本地启动一个 Hexo 服务器，方便在本地预览博客
npm install hexo-server
```

配置 Git 全局变量，在git bash

```bash
git config --global user.name "xxx"
```

生成静态文件

```bash
# 清除之前生成的静态文件
hexo clean
# 生成静态文件
hexo generate
# 部署到 Git 仓库
hexo deploy
```

成功部署

![image-20250728191210690](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291847467.png)

## 3 可能遇到的问题

如果在最后部署阶段，提示如图内容，需要将远程仓库转换为裸仓库，具体步骤如下

![image](https://cdn.jsdelivr.net/gh/Suixia111/YingXia_Blogs_images@main/blog_images202507291848746.png)

```bash
# 进入仓库目录
cd /var/git/Hexo.git
# 转换为裸仓库
git config --bool core.bare true
# 删除工作目录文件
rm -rf *
mv .git/* .
rm -dir .git
# 在服务器检查仓库权限
chown -R $USER:$USER /var/git/Hexo.git
chmod -R 755 /var/git/Hexo.git
# 前面操作会清空设置过的git钩子，需要重新添加git钩子，会是个新建文件
vim /hooks/post-receive
# 为钩子添加执行权限
chmod +x /var/git/Hexo.git/hooks/post-receive
# 内容为可以和上面一样，也可以为
#!/bin/bash
git --work-tree=/var/www/hexo --git-dir=/var/git/Hexo.git checkout -f
# 再在命令行测试触发同步
git --work-tree=/var/www/hexo --git-dir=/var/git/Hexo.git checkout -f
# 重载Nginx配置
systemctl reload nginx
```