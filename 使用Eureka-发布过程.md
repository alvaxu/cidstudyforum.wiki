## 使用Eureka Server做服务注册
由于K8S机制，两个POD之间互相连接时，每个POD都会被分配一个唯一的IP地址用于互相通信，所以在服务在注册到Eureka Server时，需要同时注册上自己的IP地址：
```
eureka: 
  instance: 
    prefer-ip-address: true        #注册到eureka时，同时注册自己的IP地址
  client:
    healthcheck: 
      enabled: true
    serviceUrl: 
      defaultZone: http://eureka1:8761/eureka/          #eureka1对应k8s上eureka server的service名字
```
## ribbon-api
ribbon有一个默认的ribbon-api 可以通过页面看到具体调用了哪个副本
```
@GetMapping("/ribbon-api/{id}")
	public String ribbonAPI(@PathVariable Integer id) {
		final ServiceInstance instance = this.loadBalancer.choose("microservername");      //选择调用哪个微服务
		final URI targetURI = URI.create(String.format("http://%s:%s/", instance.getHost(), instance.getPort()));
		return targetURI.toString();
```
## eureka集群
在K8S上使用eureka集群，需要独立发布多个eureka server，不能发布多个副本的一个eureka server
```
#eureka server1 配置
server:
  port: 8761
eureka:
  client:
    register-with-eureka: true         #需要注册到其他eureka server
    fetch-registry: true               #需要从其他eureka server发现服务
    serviceUrl:
      defaultZone: http://eureka1:8761/eureka/,http://eureka2:8762/eureka/
```
```
#eureka server2 配置
server:
  port: 8762
eureka:
  client:
    register-with-eureka: true         #需要注册到其他eureka server
    fetch-registry: true               #需要从其他eureka server发现服务
    serviceUrl:
      defaultZone: http://eureka1:8761/eureka/,http://eureka2:8762/eureka/
```
