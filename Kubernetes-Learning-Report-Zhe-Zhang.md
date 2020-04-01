# Kubernetes Learning Report

Table of Contents
=================

   * [Kubernetes Learning Report](#kubernetes-learning-report)
      * [Basic](#basic)
      * [核心组件](#核心组件)
         * [Service: 分布式集群架构的核心](#service-分布式集群架构的核心)
         * [Pod对象](#pod对象)
         * [Master：集群控制点](#master集群控制点)
         * [Node](#node)
         * [Pod](#pod)
         * [Event](#event)
         * [Service](#service)
         * [Namespace](#namespace)
   * [HomePage](#homepage)
      * [Project document](#project-document)
      * [Learning Document](#learning-document)
         * [Shidan Cheng](#shidan-cheng)
         * [Anqi Zhu](#anqi-zhu)
         * [Zhe Zhang](#zhe-zhang)

------

Kubrenetes是容器集群管理系统，作为构建组建和工具的生态系统平台，以便更轻松地部署、扩展和管理应用程序

**主要功能**：

- 基于容器的应用部署、维护和滚动升级 
- 负载均衡和服务发现 
- 跨机器和跨地区的集群调度 
- 自动伸缩 
- 无状态服务和有状态服务 
- 广泛的 Volume 支持 
- 插件机制保证扩展性

<br/>

## Basic

- **k8s将集群中机器划分为**

  - 一个Master节点
  - 一群工作节点（Node）

- **资源配额**

  - 千分之一的CPU配额为最小单位
  - 配额限定参数
    - Requests：改资源的最小申请量，系统必须满足需求
    - Limits：资源最大允许使用的两，不能被突破（当容器试图使用超过这个量的资源，会被kill重启）

- **k8s中的三种IP**

  - Node IP：是k8s集群中每个节点的物理网卡的IP地址，是一个真实存在的物理网络
    - 真实的TCP/IP流量是通过Node IP所在的物理网卡流出
  - Pod IP：一个Pod里的容器访问另一个Pod中的容器，就是通过Pod IP所在的虚拟二层网络进行通信
  - Cluster IP：虚拟的IP（无法被ping）
    - 集群内部的地址，无法在集群外部直接使用这个地址

- **负载均衡问题**：外部请求只需访问负载均衡器IP地址，尤其负责转发流量到后面某个Node的NodePort上

- **基础组件**

  - etcd：保存了整个集群的状态； 
  - apiserver：提供了资源操作的唯一入口，并提供认证、授权、访问控制、API 注册和发现等机制； 
  - controller manager：负责维护集群的状态，比如故障检测、自动扩展、滚动更新等； 
  - scheduler：负责资源的调度，按照预定的调度策略将 Pod 调度到相应的机器上； 
  - kubelet：负责维护容器的生命周期，同时也负责 Volume（CVI）和网络（CNI）的管理； 
  - Container runtime：负责镜像管理以及 Pod 和容器的真正运行（CRI）； 
  - kube-proxy：负责为 Service 提供 cluster 内部的服务发现和负载均衡

  <img src="https://pic4.zhimg.com/v2-eb385bf27a1b35c20ef7cae6d056251f_r.jpg" alt="preview" width="50%;" />

<br/>

## 核心组件

### Service: 分布式集群架构的核心

- 一个唯一指定的名字（e.g. mysql-server）
- 一个虚拟IP和端口号
- 能够提供某种远程服务
- 被影射到了提供这种服务能力的一组容器应用上
  - Service一旦创建就不会变化

### Pod对象

- 把为Service提供服务的进程放入容器中进行隔离：把每个服务进程包装到相应的Pod中，使其成为Pod中运行的一个容器
- Pod运行在节点中
- 每个Pod中运行着一个特殊的Pause容器；还有其他业务容器
- 只有提供服务的一组Pod才会被映射成一个服务

### Master：集群控制点

- 每个k8s集群中需要一个Master节点来负责整个集群的管理和控制，基本上k8s所有的控制命令都是发给他，他来负责具体的执行过程
- Master节点通常会占据一个独立的X86服务器
- Master节点上运行着一组关键进程
  - Kubernetes API Server(kube-apiserver)
  - Kubernetes Controller Manager(kube-controller-manager)
  - Kubernetes Scheduler(kube-scheduler)
  - etcd Server进程

### Node

- Node节点是k8s集群中的工作负载节点
- Master会给每个Node分配一些工作负载（Docker容器）
- 每个Node节点上都运行着一组关键进程
  - kubelet
  - kube-proxy
  - Docker Engine(docker)
- 某个Node如果在指定时间不上报信息，会被Master判定为“”失联，Master会出发“工作负载大转移”的自动流程

### Pod

- **组成**
  - 一个Pause容器（根容器）
  - 一个或多个紧密相关的用户业务容器
- **两种类型**
  - 普通Pod：创建后即呗放入etcd中存储，随后被Master调度到某个具体到Node进行绑定，可以被调度到其他的Node上
  - 静态Pod：不存放在etcd中，而是存放在某个具体的Node上的一个具体文件中，并且只能在Node上启动运行
- **特点**
  - 每个Pod都分配了唯一的IP地址（PodIP）
  - 一个Pod里多个容器共享PodIP地址
  - Pause容器的状态代表整个容器组的状态
- **Endpoint**：Pod的IP加上容器端口(containerPort)
  - 代表此Pod里一个服务进程的对外通信地址

### Event

- 一个事件的记录，记录最早产生时间、最后重现时间等（是排查故障等重要参考信息）

### Service

- 每个Servide就是微服务架构中的一个“微服务”
- Service定义了一个服务的访问入口地址
- 微服务单元通过TCP/IP进行通信
- Service与Pod通过Label Selector实现“无缝对接”
- 负载均衡器
  - 为一组Pod提供一个对外的服务端口
  - 运行在每个Node上的kube-proxy进程就是一个只能软件负载均衡器
- 每个Service分配一个全局唯一的虚拟IP地址（Cluster IP），在Service的这个那个生命州区不改变

### Namespace

- 用于实现多租户的资源隔离
- Namespace通过将集群内部的资源对象“分配”到不同的Namespace中，形成逻辑上分组的不同项目、小组或用户组