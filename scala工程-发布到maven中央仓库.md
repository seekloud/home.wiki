### 发布一共分为两个阶段：
1. 工程配置, 
    1. 添加sbt插件, 
    2. 配置build.sbt文件;
    3. 生成pgp
2. 发布到sonatype;
    1. 注册sonatype账号，发issue;
    2. issue被成功处理后，在sbt中操作publish artifacts;
    3. 在stage reposity上检查artifacts是否正确;
    4. [close] stage repository;
    5. [release] stage repository; （10-30分钟分钟后，从stage repositories 消失，去了repositories的release库）
    6. 如果是第一次release，就去issue那里留言，要求同步;
    7. 然后就是等待了
    8. https://search.maven.org/上大概2-6小时候可以搜索到；
    9. http://mvnrepository.com/ 上，大概20-40小时后可以搜索到；


#### 用到的链接:
sonatype issues地址: https://issues.sonatype.org/  
创建project的issue地址: https://issues.sonatype.org/secure/CreateIssue.jspa?issuetype=21&pid=10134  
sonatype nexus仓库地址: https://oss.sonatype.org/  

#### 一些教程:
sbt文档上的说明: https://www.scala-sbt.org/1.x/docs/Using-Sonatype.html  
sonatype的说明: https://central.sonatype.org/pages/ossrh-guide.html  
sonatype对部署包的说明: https://central.sonatype.org/pages/releasing-the-deployment.html  [很有用]  
英文教程: http://caryrobbins.com/dev/sbt-publishing/  
中文教程1: http://www.spoofer.top/2016/03/21/%E4%BD%BF%E7%94%A8sbt%E6%8F%92%E4%BB%B6%E4%B8%8A%E4%BC%A0scala%E9%A1%B9%E7%9B%AElib%E5%88%B0Maven%E4%BB%93%E5%BA%93  
中文教程2: http://ju.outofmemory.cn/entry/332353  
sbt-sonatype github: https://github.com/xerial/sbt-sonatype   
