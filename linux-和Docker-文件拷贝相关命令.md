# Linux 文件拷贝


## 一、将本机文件复制到远程服务器上

#scp /home/administrator/news.txt root@192.168.1.1:/etc/squid

/home/administrator/              本地文件的绝对路径
news.txt                          要复制到服务器上的本地文件
root                              通过root用户登录到远程服务器（也可以使用其他拥有同等权限的用户）
192.168.6.129                     远程服务器的ip地址（也可以使用域名或机器名）
/etc/squid                        将本地文件复制到位于远程服务器上的路径
 
## 二、将远程服务器上的文件复制到本机

#scp remote@www.abc.com:/usr/local/sin.sh /home/administrator

remote                           通过remote用户登录到远程服务器（也可以使用其他拥有同等权限的用户）
www.abc.com                      远程服务器的域名（当然也可以使用该服务器ip地址）
/usr/local/sin.sh                欲复制到本机的位于远程服务器上的文件
/home/administrator              将远程文件复制到本地的绝对路径

# Docker主机和容器文件拷贝

## 将主机/www/runoob目录拷贝到容器96f7f14e99ab的/www目录下。
docker cp /www/runoob 96f7f14e99ab:/www/

## 将容器96f7f14e99ab的/www目录拷贝到主机的/tmp目录中。
docker cp  96f7f14e99ab:/www /tmp/


# 附:常用的Docker命令
保存镜像：docker save -o /opt/mysql:latest.tar mysql:latest

加载镜像：docker load -i /opt/redis\:latest.tar

进入容器内部：docker exec -it c849fa0c159a bash