## 1. kube-dns 介绍

从 Kubernetes v1.3 版本开始，使用 cluster add-on 插件管理器回自动启动内置的 DNS。

Kubernetes DNS pod 中包括 3 个容器：

    kubedns：kubedns 进程监视 Kubernetes master 中的 Service 和 Endpoint 的变化，并维护内存查找结构来服务DNS请求。如下：
![](https://github.com/alvaxu/cidstudyforum/blob/master/image/kube-dns-pod_kubedns.jpg)
    dnsmasq：dnsmasq 容器添加 DNS 缓存以提高性能。如下：
![](https://github.com/alvaxu/cidstudyforum/blob/master/image/kube-dns-pod_dnsmasq.jpg)
    sidecar：sidecar 容器在执行双重健康检查（针对 dnsmasq 和 kubedns）时提供单个健康检查端点（监听在10054端口）。如下：
![](https://github.com/alvaxu/cidstudyforum/blob/master/image/kube-dns-pod_sidecar.jpg)

DNS pod 具有静态 IP 并作为 Kubernetes 服务暴露出来。该静态 IP 分配后，kubelet 会将使用 --cluster-dns = <dns-service-ip> 标志配置的 DNS 传递给每个容器。

DNS 名称也需要域名。本地域可以使用标志 --cluster-domain = <default-local-domain> 在 kubelet 中配置。

Kubernetes集群DNS服务器基于 SkyDNS 库。它支持正向查找（A 记录），服务查找（SRV 记录）和反向 IP 地址查找（PTR 记录）
kube-dns 支持的 DNS 格式

kube-dns 将分别为 service 和 pod 生成不同格式的 DNS 记录。

Service

    A记录：生成my-svc.my-namespace.svc.cluster.local域名，解析成 IP 地址，分为两种情况：
        普通 Service：解析成 ClusterIP
        Headless Service：解析为指定 Pod 的 IP 列表
    SRV记录：为命名的端口（普通 Service 或 Headless Service）生成 _my-port-name._my-port-protocol.my-svc.my-namespace.svc.cluster.local 的域名

Pod

    A记录：生成域名 pod-ip.my-namespace.pod.cluster.local
## 2. Service

Kubernetes Pod 是有生命周期的，它们可以被创建，也可以被销毁，然而一旦被销毁生命就永远结束。 通过 ReplicationController 能够动态地创建和销毁 Pod（例如，需要进行扩缩容，或者执行 滚动升级）。 每个 Pod 都会获取它自己的 IP 地址，即使这些 IP 地址不总是稳定可依赖的。 这会导致一个问题：在 Kubernetes 集群中，如果一组 Pod（称为 backend）为其它 Pod （称为 frontend）提供服务，那么那些 frontend 该如何发现，并连接到这组 Pod 中的哪些 backend 呢？

关于 Service

Kubernetes Service 定义了这样一种抽象：一个 Pod 的逻辑分组，一种可以访问它们的策略 —— 通常称为微服务。 这一组 Pod 能够被 Service 访问到，通常是通过 Label Selector（查看下面了解，为什么可能需要没有 selector 的 Service）实现的。

举个例子，考虑一个图片处理 backend，它运行了3个副本。这些副本是可互换的 —— frontend 不需要关心它们调用了哪个 backend 副本。 然而组成这一组 backend 程序的 Pod 实际上可能会发生变化，frontend 客户端不应该也没必要知道，而且也不需要跟踪这一组 backend 的状态。 Service 定义的抽象能够解耦这种关联。

对 Kubernetes 集群中的应用，Kubernetes 提供了简单的 Endpoints API，只要 Service 中的一组 Pod 发生变更，应用程序就会被更新。 对非 Kubernetes 集群中的应用，Kubernetes 提供了基于 VIP 的网桥的方式访问 Service，再由 Service 重定向到 backend Pod。

## 3. 后端服务寻址举例
### 1）创建后端服务，相关Service
鉴于大家对创建后端服务及Service的过程都比较熟悉，此处略过；
### 2）查看相关Service对象，可以看到对应的Service名称有一个相对应的ClusterIP，而Service与ClusterIP的对应关系则是保存与Kube-DNS中: 
![](https://github.com/alvaxu/cidstudyforum/blob/master/image/Get%20service%20demo.jpg)
### 3）通过iptables可以查看对应的ClusterIP的寻址路径：
![](https://github.com/alvaxu/cidstudyforum/blob/master/image/Iptables%20prerouting.jpg)
![](https://github.com/alvaxu/cidstudyforum/blob/master/image/kube-service.jpg)
![](https://github.com/alvaxu/cidstudyforum/blob/master/image/kube-svc-product.jpg)
![](https://github.com/alvaxu/cidstudyforum/blob/master/image/product_prthq.jpg)
![](https://github.com/alvaxu/cidstudyforum/blob/master/image/product_bx7nm.jpg)
至此，通过Service到ClusterIP，再到iptables的对应链路，最后到达对应的Endpoint的IP地址，一个完整的寻址过程已经完成