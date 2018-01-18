
## create

```
$ kubectl create -f ./my-manifest.yaml           # 创建资源
$ kubectl create -f ./my1.yaml -f ./my2.yaml     # 使用多个文件创建资源
$ kubectl create -f ./dir                        # 使用目录下的所有清单文件来创建资源
```

## scale

```
$ kubectl scale --replica=3 rs/foo                                    # 把名字叫foo的replicaSet资源的数量调整到3个
$ kubectl scale --current-replicas=2 --replicas=3 deployment/mysql    # 如果当前名字叫mysql的deployment副本数是2个的话，调整到3个
$ kubectl scale --replicas=3 -f foo.yaml                              # 根据foo.yaml指定的类型和名字，把相应的资源数调整到3个 
$ kubectl sacle --replicas=5 rc/foo rc/bar rc/baz                     # 调整多个资源的资源数 
```

## delete

```
$ kubectl delete -f ./pod.json                  # 删除资源
$ kubectl delete pod,service baz foo            # 删除资源名字是baz和foo的pod以及service
$ kubectl delete pods,services -l name=myLabel  # 删除label为name=myLabel的资源
```

## get

```
$ kubectl get services                          # 列出所有 namespace 中的所有 service
$ kubectl get pods --all-namespaces             # 列出所有 namespace 中的所有 pod
$ kubectl get pods -o wide                      # 列出所有 pod 并显示详细信息
$ kubectl get deployment my-dep                 # 列出指定 deployment
```

## describe

```
$ kubectl describe nodes my-node     # 使用详细输出来描述资源
$ kubectl describe pods my-pod
```

## replace

```
$ kubectl replace -f ./pod.json                # 替换资源
$ kubectl replace --force -f ./pod.json        # 强制替换，删除后重新创建资源。会导致服务中断。
```

## label

```
$ kubectl label pods my-pod new-label=awesome                      # 添加额外的新标签
```

## logs
```
$ kubectl logs my-pod                                 # dump 输出 pod 的日志（stdout）
$ kubectl logs my-pod -c my-container                 # dump 输出 pod 中容器的日志（stdout，pod 中有多个容器的情况下使用）
$ kubectl logs -f my-pod                              # 流式输出 pod 的日志（stdout）
$ kubectl logs -f my-pod -c my-container              # 流式输出 pod 中容器的日志（stdout，pod 中有多个容器的情况下使用）
```