# Docker Learning Report

Table of Contents
=================

   * [Docker Learning Report](#docker-learning-report)
     * [背景](#背景)
     * [三个概念](#三个概念)
     * [镜像](#镜像)
     * [容器](#容器)
     * [仓库](#仓库)

------

Docker是一个虚拟环境容器，可以将开发环境、代码、配置文件等一并打包到容器中，并发布和应用到任意平台

## 背景

- 环境配置一直是软件开发的麻烦事儿，用户必须保证操作系统的设置、各种库和组件的安装；开发者开发的应用换台计算机很难跑起来
- **虚拟机**：在一个操作系统中运行的另一个操作系统，而在底层来看，虚拟机就是一个普通文件，不用了就删掉
  - 占用资源多
  - 冗余步骤多
  - 启动慢
- **Linux容器(Linux Containers)**: 不是完整的操作系统，而是对进程进行隔离，在正常进程外面套了一个保护层
  - 启动快：启动容器相当于启动本机的一个进程，而不是启动一个操作系统
  - 占用资源少
  - 体积小：只包含要用到的组件
- **Docker**：将应用程序与该程序的依赖打包在同一个文件里，运行这个文件，就会生成一个虚拟容器，程序就在这个虚拟容器中运行，不用担心真实物理机的环境问题
  - 弹性的云服务：随开随关，动态扩容
  - 组建微服务架构：一台容器可以跑多个容器，本机就可以模拟出微服务架构



## 三个概念

- **镜像 Image**：把应用程序和依赖打包到image文件里（模板，提供运行环境）

  > 例如一个Ubuntu镜像就是一个包含Ubuntu操作系统环境的模板

- **容器 Container**：类似于轻量级沙盒，相当于一个极简的Linux系统(root权限、进程空间、用户空间】网络空间等)，以及运行在其中的应用程序；Docker利用容器运行、隔离各个应用，互不影响

- **仓库 Repository**：集中存放镜像文件的地方



## 镜像

- **下载已有镜像**

  ```bash
  docker search centos	# 查看centos镜像是否存在
  docker pull centos	# 获取镜像
  docker images		# 查看系统当前images信息
  ```

- **新建自有镜像**

  1. 利用镜像启动容器后修改 -> commit提交更新后的副本

     ```bash
     docker run -it centos:latest /bin/bash
     # 修改容器
     exit
     docker commit -m "xxx" -a "doublez" 72f1a8a0e394 doublez/centos:modify
     # -m指定说明信息  -a指定用户信息 7xxx代表容器id(要用centos里root@后面的)
     # doublez/centos:modify 目标镜像的用户名、仓库名、tag信息
     docker run -it doublez/centos:modify /bin/bash		# 这里就可以直接使用更改后的环境里
     ```

  2. 利用Dockerfile创建镜像: 创建`Dockerfile/Dockerfile`

     ```dockerfile
     # 说明该镜像以哪个镜像为基础
     FROM centos:latest
     # 构建者基本信息
     MAINTAINER doublez
     # 在build这个镜像时执行的操作
     RUN echo "hello" > test.txt
     # 拷贝本地所有文件到镜像中的buuuf文件夹去
     COPY ./* /buuuf/
     ```

     ```bash
     docker build -t="doublez/centos:this_is_tag" .
     # 最后的 . 代表在当前目录寻找Dockerfile
     ```

- **删除镜像**：删除镜像前需要删除依此镜像为基础的容器

  ```bash
  docker ps -a		# 查看正在运行的container
  docker stop $(docker ps -a -q)
  docker rm [CONTAINER ID]
  docker rmi [IMAGE ID]
  ```

- **保存镜像**

  ```bash
  docker save -o centos.tar doublez/centos:git
  ```

- **加载镜像**

  ```bash
  docker load -i centos.tar
  ```

  

## 容器

- **基于镜像启动容器**: `docker run`
  - `-it`: i表示打开并保持stdout；t表示分配一个终端
    - `exit`退出则容器处于Exit状态
    - `ctrl+p ctrl+q`退出则后台退出，容器一直运行，容器状态为Up
  - `-d`：后台运行
    - 此时所有输出都到log中，`docker logs [container_name]/[container_id]`查看
    - 后台启动后想进入容器：`docker attach [container_name]/[container_id]`



## 仓库

- **登陆DockerHub**：`docker login`
- **将本地镜像推送到DockerHub上**: `docker push doublez0108/centos:xxx`
- **任何人从仓库中下载镜像**: `docker pull doublez0108/centos:xxx`
- **镜像的更新**
  - 创建容器后更改，commit，push到仓库中
  - 更新Dockerfile