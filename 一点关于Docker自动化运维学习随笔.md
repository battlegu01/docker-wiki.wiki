# Docker自动化运维随笔
**目录**

- [写在前面的话](#写在前面的话)
- [关于Docker](#关于Docker)
## 写在前面的话
> 之前一直听说过Docker，自己也尝试用Docker部署过几个小型的Storm集群，主要不想配置相关的环境，可以直接从Docker-Hub上Pull下来使用，因此大致了解Docker的主要功能。但一直没觉得相较于其他虚拟机技术，或者容器化技术Docker的优势在哪里，也不知道在工业领域Docker这么炙手可热的原因。最近上了几趟赵远老师的课程，对Docker* 在自动化运维，持续集成方面的应用有了一个初步的了解，这里写一点相关的介绍和感想吧。
## 关于Docker
### 什么是Docker
> Docker is an open platform for developing, shipping, and running applications. Docker enables you to separate your applications from your infrastructure so you can deliver software quickly. With Docker, you can manage your infrastructure in the same ways you manage your applications. By taking advantage of Docker’s methodologies for shipping, testing, and deploying code quickly, you can significantly reduce the delay between writing code and running it in production.([Docker官方文档](https://docs.docker.com/engine/docker-overview/))
***
Docker是一种适用于开发，部署和运行应用的开放平台，使得我们能够将应用从基础环境中分离并快速部署。在Docker的基础上，我们的环境配置将使用通用的方法去进行。基于Docker开发的应用，不需要重复得进行环境的重复配置，有效的减少了程序开发和应用部署之间的时间间隔。
### Docker基本组件
<img src="https://github.com/battlegu01/docker-wiki/raw/master/docker-architecture.png" width="500px" />

* Docker Host<br/>
Docker Host我的理解是运行有Docker服务的主机或者虚拟机
* Docker Daemon<br/>
感觉这个被看作为Docker的守护进程，负责监听Docker API的请求、Docker容器的管理等重量级的工作，同时也负责与其他Docker守护进程通信，实现一个有效的Docker服务。
* images<br/>
镜像，我的理解就是包含了软件运行所需的各类系统环境的依赖集合，包括操作系统、数据库和各类中间件
* container<br/>
区别于镜像，container是docker守护进程管理的一个实例，可以看做一个轻量级的虚拟机，能够灵活的共享宿主机的资源，通常从镜像中创建容器实例。
* Registry<br/>
我的理解是镜像仓库，类似github仓库一样，可以实现镜像的push，pull等操作，从而实现镜像的共享和自动获取
* Client<br/>
客户端，通过对守护进程的API接口的调用实现用户与Docker服务的交互，常见的有CLI命令行界面