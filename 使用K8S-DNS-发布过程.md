## K8S DNS
DNS 服务器监视着创建新  Service  的 Kubernetes API，从而为每一个  Service  创建一组 DNS 记录。 如果整个集群的 DNS 一直被启用，那么所有的  Pod  应该能够自动对  Service  进行名称解析。

例如，有一个名称为  "my-service"  的  Service ，它在 Kubernetes 集群中名为  "my-ns"  的  Namespace  中，为  "my-service.my-ns"  创建了一条 DNS 记录。 在名称为  "my-ns"  的  Namespace  中的  Pod  应该能够简单地通过名称查询找到  "my-service" 。 在另一个  Namespace  中的  Pod  必须限定名称为  "my-service.my-ns" 。 这些名称查询的结果是 Cluster IP。

Kubernetes 也支持对端口名称的 DNS SRV（Service）记录。 如果名称为  "my-service.my-ns"  的  Service  有一个名为  "http"  的  TCP  端口，可以对  "_http._tcp.my-service.my-ns"  执行 DNS SRV 查询，得到  "http"  的端口号。

Kubernetes DNS 服务器是唯一的一种能够访问  ExternalName  类型的 Service 的方式。


## 使用Ribbon调用的代码改造
Controller层面
```
@GetMapping("/test/{id}&{username}")
@HystrixCommand(fallbackMethod = "findDefaultUser")
public User testGetMultiParam(@PathVariable("id") Integer id, @PathVariable("username") String username) {
	return this.restTemplate.getForObject("http://microservice-provider-name:port/test/{id}&{username}", User.class, id, username);
        //microservice-provider-name 对应被调用微服务发布在K8S上的service名称
        //port对应被调用微服务发布在K8S上的service的内部端口号
}

@GetMapping("/users/{id}")
public User findById(@PathVariable Integer id) {
	return this.restTemplate.getForObject("http://microservice-provider-name:port/users/{id}", User.class, id);
}

public User findDefaultUser(Integer id, String username) {
	return new User(-2, "默认用户2", 1);
}
```
yml文件
```
ribbon:  
  eureka:  
   enabled: false
#ribbon默认会去使用eureka，如果没有eureka需要禁用
```

## 使用Feign调用的代码改造
FeignClient改造
```
@FeignClient(name = "microservice-provider-name", url = "http://microservice-provider-name:port", fallback = UserFeignClientFallback.class)
//需要增加url属性
public interface UserFeignClient {
	@RequestMapping(value = "/users/{id}", method = RequestMethod.GET)
	public User findById(@PathVariable("id") Integer id);
}
```