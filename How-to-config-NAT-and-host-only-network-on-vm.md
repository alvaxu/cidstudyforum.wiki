# 用NAT网络实现共享上网（通过主机的上网卡），用host-only网卡为主机和各个虚机组成内网，但不能上网（故该网不设gateway)
1. 在主机上正确安装virtual box

2. 设置目标如下

   ![NAT逻辑图](images/natlogical.png)

   ![Hostonly逻辑图](images/hostonlylogical.png)

   ![综合图](images/complex.png)

   ​

3. 网络全局设置如下图
  ![](images/1.png)
  ![](images/2.png)

4. 此时主机会虚拟出一块hostonly网卡,而NAT所用网卡则为与实际网卡共享，因此可通过该网卡访问internet
  ![](images/hostonly.png)

5. 虚机网卡配置如下图
  ![](images/vmnat.png)
  ![](images/vmhostonly.png)

6. 虚机启动后，会有两个虚拟网卡enp0s3和enp0s8，（可用命令ifconfig看）
  enp0s3的默认配置是自动获得地址，为NAT网段的地址，同时会有default gateway 如下图
   ![](images/nat1.png)
  通过ubuntu的网络配置工具可对enp0s8进行配置，可以分配固定ip地址
  不同虚机给不同的ip，比如我的主机ip是192.168.122.1，master虚机为192.168.122.20，node1虚机为192.168.122.30.但不要设default gateway，因为上网走的是NAT网络

7. 最终的路由类似下图（用route命令看）
  ![](images/route.png)

8. 此时你的虚机即可以上网，又可以与主机连成局域网进行通讯了。


