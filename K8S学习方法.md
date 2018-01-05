一、人员分组：  
我们一共分5组，每组共享一个进度(最好每个人机子上都能装):  
Liuyang,  malili,   

Wangjian, zhangyijun  

Guiruiyu, zhaojiong  

Zhangtao Zhangxiaoying, lijiarong   

Zhangjun  sunpengfei，liyanjun

二、User Stories：  
Story1: 作为软件开发管理部门成员，我希望能了解springcloud框架微服务发布到容器云平台的过程，以便于了解微服务运行环境和对DevOps有更深刻的了解，符合部门的发展要求  
Task 1：按照王春晓提供的文档和虚机镜像模板，安装k8s的master和node1到两个ubuntu虚机上（用oracle vm virtualbox管理器），了解k8s的基本操作工具kubectl等  
Task 2: 按照https://segmentfault.com/a/1190000004861499 和 http://blog.csdn.net/opensure/article/details/46595243 的指导，完成kubernetes实战-基于redis和docker的留言簿案例  
Task 3: 将自开发的微服务做成镜像，并部署到k8s 容器环境中，在K8S环境中演示微服务功能

Story2: 作为微服务框架的制定部门的成员，我希望了解springcloud微服务框架和istio (service mesh微服务框架)的异同点，以及istio对微服务治理的各种方法。以便于更好地制定springcloud微服务框架的使用指导书，并为未来制定基于service mesh微服务框架的使用指导书做好技术准备  
Task 1 :按照https://istio.io/docs/guides/bookinfo.html#running-on-kubernetes 的指导，在k8s环境上完成istio0.2.4的安装，完成Bookinfo应用案例的部署。  
Task 2: 以bookinfo为基础，学习istio的intelligent Routing等功能的实现。  
Task 3: 尝试将自己的微服务改成istio架构，实现应用各个功能。

Story3（Nice to have）: 作为软件开发管理部门的成员，我希望能掌握git和github的使用，为将来公司的项目使用或者迁移到git做好准备。  
Task 1：了解GIT的基本原理和机制，熟悉基本的GIT命令  
Task 2：分享GIT的分支原理和常用分支策略最佳实践  
Task 3：GIT的分支管理练习

三、学习计划：  
因为工作原因，我们计划2周一个迭代，从下周开始第一个迭代
下周一花半个小时召集所有人：1）刘洋帮助share一些基本概念和任务目标;  2)让团队了解学习协作的基本方法和规范。
Sprint1：Story1
Sprint2: 待定（Story2）
Sprint3: 待定（Story3 etc.)

四、学习方法：  
1.站会：每周1，3，5早上9点半有一个10分钟左右的站会，每个组有一个人站出来花最多2分钟说一下1）昨天完成了什么？
2）今天要接着学什么？
3）遇到了哪些还没有解决的问题和障碍？

2.关于任务：
1）承诺的学习任务需要想办法完成，否则需要向团队解释遇到了什么问题阻碍或者有什么特殊原因。
2）每个小组需要始终保持1个任务在in progress,不能没有，也不能同时有两个。
2）每个小组里两个人都完成该任务，才算完成，一旦完成后可以在白板（或github）里挪动该任务到done。

3.遇到问题和阻碍：
1）如果是可以研究的问题先自己花1-2小时或者查阅wiki看问题是否能够解决；
2）如果不是关键学习问题或者自己花时间解决不了的，及时找同事帮忙解决。（在敏捷里我们也提倡让scrum master及时了解情况以获得最佳的协调帮助，但因为是学习任务，我们这里还是大家相互帮助会更好）
3）如果问题在当天悬而未决的，可以在Github上提一个issue, 并在第二天的站会上提及该问题。
4）任何解决了的问题，如果比较常见也有记录价值的，请在Github的wiki上记录该问题及其解决方案或思路 。

4.总结会：Sprint结束后有一个一小时左右的总结会（敏捷里本来有3个基本活动，这里先并做一个再看情况改进）：
1）先花20分钟review学习成果(具体形式待定)；
2）再花30分钟做回顾，改进学习方式方法规则和学习目标等；
3）再花10分钟对下面两周的学习目标做简单的计划和调整。

5.每周周初需要liuyang做一些分享，对接下来可能要完成的学习目标进行一些简单的演示和讲解。

6.如果有较长时间休假或者大规模休假，或者上面的方法有问题，我们再随时做调整。