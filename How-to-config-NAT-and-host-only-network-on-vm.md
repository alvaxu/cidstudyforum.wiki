# 用NAT网络实现共享上网（通过主机的上网卡），用host-only网卡为主机和各个虚机组成内网，但不能上网（故该网不设gateway)
1. 在主机上正确安装virtual box
2. 网络全局设置如下图
  ![](images/全局1.png)
  ![](images/全局2.png)
3. 此时主机会虚拟出一块hostonly网卡,而NAT所用网卡则为与实际网卡共享，因此可通过该网卡访问internet
  ![](images/主机hostonly虚拟网卡.png)
4. 虚机网卡配置如下图
  ![](images/虚机网卡配置nat.png)
  ![](images/虚机网卡配置hostonly.png)
5. 虚机启动后，会有两个虚拟网卡enp0s3和enp0s8，（可用命令ifconfig看）
  enp0s3的默认配置是自动获得地址，为NAT网段的地址，同时会有default gateway 如下图
   ![](images/虚机网卡配置nat实际属性1.png)
  通过ubuntu的网络配置工具可对enp0s8进行配置，可以分配固定ip地址
  不同虚机给不同的ip，比如我的主机ip是192.168.122.1，master虚机为192.168.122.20，node1虚机为192.168.122.30.但不要设default gateway，因为上网走的是NAT网络
6. 最终的路由类似下图（用route命令看）
  ![](images/虚机网卡配置nat实际属性默认路由.png)
7. 此时你的虚机即可以上网，又可以与主机连成局域网进行通讯了。


