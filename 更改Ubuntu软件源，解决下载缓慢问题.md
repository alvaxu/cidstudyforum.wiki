查看所用的源

[plain] view plain copy
$ sudo vim /etc/apt/sources.list  

由于安装的Ubuntu Server 16.04.1 LTS是英文版的，软件源就默认都是 us.archive.ubuntu.com（英国） 的，所以很慢。


为了提高下载速度，将源改为国内的 cn.archive.ubuntu.com ，现在 cn.archive.ubuntu.com 指向阿里云的开源镜像站 mirrors.aliyun.com，下载速度很快。


1. 重命名原来的源作为备份：

[plain] view plain copy
$ sudo mv /etc/apt/sources.list sources.list_backup  

2. 新建一个sources.list文件
[plain] view plain copy
$ sudo vim /etc/apt/sources.list  
输入如下内容并保存退出：

deb http://cn.archive.ubuntu.com/ubuntu/ xenial main restricted  
deb http://cn.archive.ubuntu.com/ubuntu/ xenial-updates main restricted  
deb http://cn.archive.ubuntu.com/ubuntu/ xenial universe  
deb http://cn.archive.ubuntu.com/ubuntu/ xenial-updates universe  
deb http://cn.archive.ubuntu.com/ubuntu/ xenial multiverse  
deb http://cn.archive.ubuntu.com/ubuntu/ xenial-updates multiverse  
deb http://cn.archive.ubuntu.com/ubuntu/ xenial-backports main restricted universe multiverse  
deb http://security.ubuntu.com/ubuntu xenial-security main restricted  
deb http://security.ubuntu.com/ubuntu xenial-security universe  
deb http://security.ubuntu.com/ubuntu xenial-security multiverse  



3. 更新apt软件源：

[plain] view plain copy
$ sudo apt-get update  
结束，以后更新下载软件就快多了。
