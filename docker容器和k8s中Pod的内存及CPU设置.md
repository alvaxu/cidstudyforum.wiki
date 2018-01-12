1.  Docker中运行Container时，常常要指定对应的Container的内存使用情况，可以使用docker run -m名进行设置，举例如下：
docker run -it --rm -m 100M --memory-swap -1 ubuntu-stress:latest /bin/bash


目前 Docker 支持内存资源限制选项

    -m, --memory=""
        Memory limit (format: <number>[<unit>]). Number is a positive integer. Unit can be one of b, k, m, or g. Minimum is 4M.
    --memory-swap=""
        Total memory limit (memory + swap, format: <number>[<unit>]). Number is a positive integer. Unit can be one of b, k, m, or g.
    --memory-swappiness=""
        Tune a container’s memory swappiness behavior. Accepts an integer between 0 and 100.
    --shm-size=""
        Size of /dev/shm. The format is <number><unit>. number must be greater than 0. Unit is optional and can be b (bytes), k (kilobytes), m (megabytes), or g(gigabytes). If you omit the unit, the system uses bytes. If you omit the size entirely, the system uses 64m.
        根据实际需求设置，这里不作过多的介绍
    --memory-reservation=""
        Memory soft limit (format: <number>[<unit>]). Number is a positive integer. Unit can be one of b, k, m, or g.
    --kernel-memory=""
        Kernel memory limit (format: <number>[<unit>]). Number is a positive integer. Unit can be one of b, k, m, or g. Minimum is 4M.
        kernel memory 没有特殊需求，则无需额外设置
    --oom-kill-disable=false
        Whether to disable OOM Killer for the container or not.
更多参数可参考docker run --help命令

2.  k8s中设置pod及container的内存及CPU使用，k8s中定义了limits对象，用于对container和pod进行资源使用的限制，举例如下：
# 内容如下
##############################
apiVersion: v1
kind: LimitRange
metadata:
  name: mylimits
spec:
  limits:
  - max:
      cpu: "2"
      memory: 1Gi
    min:
      cpu: 200m
      memory: 6Mi
    type: Pod

  - default:
      cpu: 300m
      memory: 200Mi
    defaultRequest:
      cpu: 200m
      memory: 100Mi
    max:
      cpu: "2"
      memory: 1Gi
    min:
      cpu: 100m
      memory: 3Mi
    type: Container
##############################
Pod相关限制：
cpu最大限制2核, 最小200MHZ
内存最大限制1G, 最小6M

Container相关限制：
cpu最大限制2核, 最小200MHZ
内存最大限制1G, 最小6M

默认启动cpu最大限制300MHZ, 内存最大限制200M

