## github上传不输密码  
正常情况下，将本地修改上传到github的时候，都要权限校验，需要输入用户名和密码，经常操作，会非常麻烦，通过以下设置，每次上传无需再次进行手工输入用户名和密码。

【Step1-创建密钥】Generate SSH KEY 

[![综合图](images/g1.png)

【Step2-添加密钥】去你的代码托管服务器，你的账号设置中，添加它。 

比如在Github中的地址，title随意，比如你可以用Home,company等作为标识来区别。 

![综合图](images/g2.png)

账号保存 

如果不做设置的话，每次提交的时候，都会询问你填写密码。于是我们先来把这个设置好。 

【Step3.1-添加环境变量】

我的电脑 - 属性 - 高级系统设置 - 环境变量 - 新建变量

变量名HOME，变量值%USERPROFILE%

![综合图](images/g3.png)

![综合图](images/g4.png)

![综合图](images/g5.png)

![综合图](images/g6.png)

【Step3.2-创建账号文件】 

开始 - 运行 中打开%Home%，即windows的管理员账号文件夹。 

新建一个名为"_netrc"的文件，填写你要保存的服务器地址及账号密码，保存。 

![综合图](images/g7.png)

[![综合图](images/g8.png)