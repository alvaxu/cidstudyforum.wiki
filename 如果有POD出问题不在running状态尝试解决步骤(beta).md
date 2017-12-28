在学习中，遇到过几次pods卡死在container creating， error， CrashLoopBackOff 状态或者是completed的，可以试着用以下步骤来解决：  

1. 如果同个RC下有其他pod是running的，服务功能没受影响，也不是处女座或者实在有时间，可以忽略。  
2. 如果功能有问题，请确保kubernates集群(master和所有node)主机运行正常，网络组件以及网络连接正常。  
3. 如果2没有问题，请检查相关创建和配置的yaml/yml/json文件,确保各项配置正确，比如和最新的一些其他更改有无冲突，镜像名还对不对等等。  
4. 如果3没有问题，请使用如下命令查询该pod运行的具体情况及日志， 然后根据日志中反映的问题去应对。  
   kubectl describe pod [ThePodName]  
   如果该pod不在default namespace下，请再加上它的namespace:  
   kubectl describe pod [ThePodName] -n [Namespace]  
5. 如果日志中的问题无法解决或者摸不着头脑，可以直接删除该pod，kubernetes会再根据配置重新创建，配置没问题的话一般重新创建出来的就是好用的了（记得喊阿阿弥托福）:  
   kubectl delete pod [ThePodName] -n [Namespace]  
6. 如果还是不能解决问题，请尝试重启master或者相关的node系统^^  
7. 如果还是没用，（限无数据学习环境）请尝试用kubectl删除RC,service等相关配置，如果是系统级服务，比如flannel,再查找系统存储中的配置文件夹并删除相关文件，然后用kubectl重新创建一遍。  
8. 寻求更多其他帮助比如找人或者在社区（比如[stackoverflow](https://stackoverflow.com/questions/tagged/kubernetes?mixed=1)）提问，问题总是能解决的，实在解决不了，那只就能终极大杀器--重装。  
自己虽然通过以上步骤解决了一些问题，但因为学习时间和对kubernetes的理解都非常有限，希望大家能补充纠正或者告诉我这不是个问题没啥用我来删掉。