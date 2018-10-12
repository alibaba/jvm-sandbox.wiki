## 发布日志

### 版本号声明

**`大版本`**.**`小版本`**.**`漏洞修复`**

- **大版本**  
  程序的架构设计进行重大升级或重大改造

- **小版本**  
  增加新的命令和功能

- **漏洞修复**  
  对现有版本进行漏洞修复和增强

### 版本号兼容性声明

- 整个沙箱容器的兼容性说明大概分为四大类

  1. **热升级兼容性**  
     > 由于沙箱容器有热升级功能，你可以使用`-S`命令关闭一个沙箱容器，重新启动一个新容器版本。实现不重启JVM的情况下完成沙箱容器的热升级。
   

  1. **客户端与服务端兼容性**  
     > 沙箱是经典的C/S架构，通讯协议采用HTTP，沙箱容器作为服务端，操作脚本（sandbox.sh）作为客户端，通过服务端暴露的RESTFUL-api完成操作。

  1. **命令兼容性**  
     > 沙箱容器在不断的演进过程中，会完善的容器管理的命令，每次升级考虑到用户对命令的理解习惯。
   
  1. **API兼容性**  
     > 正式发布到MAVEN中央仓库的API，每次升级需要考虑升级之后的兼容情况。

- 整体兼容性

  - **不兼容**：默认当成无法兼容处理，每次升级主版本之前一定要经过充分的测试
  - **不承诺**：默认可以当成兼容处理，如若升级时出现无法向下兼容的点会在升级文档中给出
  - **兼容**：君子一诺，驷马难追！

  ||大版本|小版本|修复版本|
  |---|:---:|:---:|:---:|:---:|
  |**API兼容性-编译**|兼容|兼容|兼容|
  |**API兼容性-功能**|不承诺|兼容|兼容|
  |**容器热升级兼容性**|不承诺|兼容|兼容|
  |**命令兼容性**|不承诺|不承诺|兼容|


### 最新版本

- **1.0.16** [二进制包下载](https://ompc.oss-cn-hangzhou.aliyuncs.com/jvm-sandbox/release/sandbox-1.0.16-bin.zip)

  - **功能特性**

    1. JVM-SANDBOX的容器版本和API版本保持一致的版本号，规避用户识别容器对API兼容性的困难，同时去掉主版本号的概念。
    1. 新增流程控制：可以通过流程控制来实现主动忽略掉某一个过程后续所有事件
       - ProcessController.noneImmediately()
       - ProcessController.noneImmediatelyWithIgnoreProcessEvent()
       - ProcessController.throwsImmediatelyWithIgnoreProcessEvent()
       - ProcessController.returnImmediatelyWithIgnoreProcessEvent()
    1. 修复agent启动时会匹配到ModuleClassLoader类并进行增强的BUG
    1. 修复agent启动慢的问题
    1. 修复sandbox.properties当出现两行相同KEY配置时，以第一次出现的配置为准的BUG，现以最后一次出现的KEY为准，更符合配置人的习惯
    1. 调整sandbox-logback.xml的配置，符合当前版本的logback
    1. 修复当前JVM-SANDBOX容器无法跑在JDK6上的BUG，jetty8在v20120308版本之前才能跑在JDK6上
    1. 修复SandboxClassLoader查找资源会找到AppClassLoader的问题 #14 #85
    1. 修复卸载JVM-SANDBOX容器的时候，引发空指针的问题
    1. 修复“通过-I -P指定host和端口不生效”的问题 #87
    1. 修复module使用`sandbox-module-starter`完成工程搭建时会让工程使用到错误的slf4j库版本的问题

  - **不兼容声明**

    无！

  - **API**

     |GROUP-ID|ARTIFACT-ID|VERSION|
     |---|---|---|
     |com.alibaba.jvm.sandbox|sandbox-api|1.0.16|
     |com.alibaba.jvm.sandbox|sandbox-module-starter|1.0.16|


### 历史版本

- [**0.1.0.7**](http://ompc.oss-cn-hangzhou.aliyuncs.com/jvm-sandbox/release/sandbox-0.1.0.7-bin.zip)

  > 沙箱容器"脊柱"版本发布，简化API和module编写复杂度

  - **功能特性**

     1. 强化匹配过滤器
     1. 链式API的EventWatchBuilder
     1. 支持子类、实现类匹配
     1. 新增`sandbox-module-starter`模块方便模块开发
     1. 兼容老版本内部类匹配问题
     1. 修复方法匹配的严重问题，忘记匹配方法名
     1. 修复方法匹配的严重问题，匹配参数列表时用了Set，导致方法中有参数类型相同的被压缩，从而得到一个错误的参数列表
     1. 修复SANDBOX容器热升级不生效的问题
     1. 修复问题 #63 #67 #68 #69

  - **不兼容声明**

     0.1.0.6（含）之前的版本，因为容器的热升级逻辑有问题，所以无法正确卸载。所以无法兼容0.1.0.6（含）之前的版本的容器热升级。因为原有的容器热版本升级本身就存在BUG，0.1.0.7版本是为了解决这个BUG的发布。

     为了避免用户对版本跳跃过大的担心，所以不提升大版本号，仅做修复版本。
     
     > 容器热升级特指：JVM-SANDBOX容器版本在不重启目标JVM情况下进行新版本加载！

  - **API**

     |GROUP-ID|ARTIFACT-ID|VERSION|
     |---|---|---|
     |com.alibaba.jvm.sandbox|sandbox-api|1.0.15|
     |com.alibaba.jvm.sandbox|sandbox-common-api|1.0.15|
     |com.alibaba.jvm.sandbox|sandbox-provider-api|1.0.15|
     |com.alibaba.jvm.sandbox|sandbox-module-starter|1.0.15|

- [**0.1.0.2**](http://ompc.oss-cn-hangzhou.aliyuncs.com/jvm-sandbox/release/sandbox-0.1.0.2-bin.zip)

  > 沙箱容器大版本号升级，支持单JVM多命名空间部署功能

  - **功能特性**

     1. **支持单JVM多命名空间部署，不同命名空间下的沙箱容器将会独立运作**
     1. `@Http`注解支持通配符表达式
     1. 修复在JDK9下运行报错的问题

  - **不兼容声明**

     |兼容功能点|兼容情况|
     |---|---|
     |容器热升级兼容性|不兼容|
     |C/S兼容性|不兼容|

  - **小版本更新**

    - **0.1.0.1**
      1. 【修复】：引用了`1.3.1`版本的javax.annotations-api，这个版本是在1.8的环境下编译的，会导致使用时候出现版本错误，应该降低为`1.2`
      1. 【修复】：沙箱容器没有做到模块在做字节码增强时，能增强到自己所生成的子ClassLoader所加载的类问题

    - **0.1.0.2**
      1. 【修复】：解决问题#11
      1. 【修复】：修复无法正确加载到"javax.annotation.Resource$ElementType"的问题

  - **API**

     |GROUP-ID|ARTIFACT-ID|VERSION|
     |---|---|---|
     |com.alibaba.jvm.sandbox|sandbox-api|1.0.9|
     |com.alibaba.jvm.sandbox|sandbox-common-api|1.0.2|
     |com.alibaba.jvm.sandbox|sandbox-provider-api|1.0.1|

- [**0.0.1.c**](http://ompc.oss-cn-hangzhou.aliyuncs.com/jvm-sandbox/release/sandbox-0.0.1.c-bin.zip)

  > 沙箱容器第一次正式发布，实现所有核心功能

  - **功能特性**

    1. 第一个正式版本，实现了所有核心功能，并经过了阿里内部大规模部署验证
    1. 正式支持`-S`参数，允许关闭和热更新容器（受版本号约束）
    1. 正式向maven中央仓库提交API

  - **API**

    |GROUP-ID|ARTIFACT-ID|VERSION|
    |---|---|---|
    |com.alibaba.jvm.sandbox|sandbox-api|1.0.9|
    |com.alibaba.jvm.sandbox|sandbox-common-api|1.0.1|
    |com.alibaba.jvm.sandbox|sandbox-provider-api|1.0.1|