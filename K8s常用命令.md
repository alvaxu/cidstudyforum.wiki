安装好k8s集群之后，我们常需要使用一些命令来查看k8s的集群状态，以下列举经常会使用的命令：

##获取kubectl命令帮助信息##

kubectl --help

##获取kubectl get命令帮助信息##

kubectl get --help

##获取集群中节点及状态信息##

kubectl get node

##获取集群中pod节点状态信息##

kubectl get pod podName

##查看pod状态及启动过程，常用于查错##

kubectl describe pod podName

##监控Pod状态的变化##

kubectl get pod -w

##查看 Pod 的日志##

kubectl logs podName

kubectl logs my-pod -c containerName

kubectl logs -f podName

kubectl logs -f podName -c containerName

##创建k8s对象##

kubectl create -f filePath/fileName

##删除k8s对象##

kubectl delete -f filePath/fileName







**PS:**
可以通过安装kubeshell来获取命令的提示信息，可使用如下命令进行安装：
1. 下载Pip：
wget "https://pypi.python.org/packages/source/p/pip/pip-1.5.4.tar.gz#md5=834b2904f92d46aaa333267fb"

2. 安装Pip：

tar -xzvf pip-1.5.4.tar.gz

cd pip-1.5.4

python setup.py install

3. 安装kube-shell
pip install kube-shell



##更多命令，可参考如下链接##

https://jimmysong.io/kubernetes-handbook/guide/using-kubectl.html