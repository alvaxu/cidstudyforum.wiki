# 通过克隆的方式复制镜像


有时为了装多个同样的系统，需要备份多个VirtualBox的vdi文件，但vdi有个uuid值，同个虚拟机中是不能同时存在两个同样uuid的介质的，普通的复制文件所得到的uuid是一样的。所以这时，我们可以通过自带的方法复制vdi文件，这样就会产生两个uuid值不一样的文件的

 
在VirtualBox安装目录下有个VBoxManage.exe文件，我们可以通过这个文件来复制vdi文件。通过cmd进入安装文件夹，代码如下：
VBoxManage clonehd "I:\VBOX\RHEL5.4\5.4.vdi" "I:\VBOX\RHEL5.4\5.4.clone.vdi"



# 直接修改uuid

vboxmanage internalcommands sethduuid  Ubuntu-dev.vdi  