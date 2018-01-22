## JVM-SANDBOX用户手册

### 环境要求

1. JDK6+
1. Linux／UNIX／MacOS；暂不支持Windows，主要是一些脚本需要改造

### 安装容器

- **在线安装**

  > 待完善在线安装脚本
  
- **本地安装**

  - 首先需要[**下载**](http://ompc.oss-cn-hangzhou.aliyuncs.com/jvm-sandbox/release/sandbox-stable-bin.zip)最新稳定版本
  
  - 下载完成并解压之后，在sandbox目录下执行安装脚本<span style="color:#9E0000">**./sandbox/install-local.sh**</span>，并指定沙箱的安装目录。如若不指定，默认的安装目录是<span style="color:#9E0000">**${HOME}/.opt**</span>

     ```shell
     cd sandbox
     ./install-local.sh
     ```
     
   - 成功安装会有以下输出。安装指定安装目录之后，沙箱脚本的工作目录将为你所指定的安装目录。
   
     ```shell
     VERSION=0.0.1.c
     PATH=/Users/luanjia/.opt/sandbox
     install sandbox successful.
     ```
- **绿色运行**

  JVM-SANDBOX被设计为不需要安装也能正常执行。沙箱在启动过程中需要定位到配置文件和几个核心JAR包。如果直接运行，则沙箱的工作目录为./sandbox所在的目录；

### 启动方式

沙箱有两种启动方式：ATTACH和AGENT

- **ATTACH方式启动**  
  即插即用的启动模式，可以在不重启目标JVM的情况下完成沙箱的植入。原理和GREYS、BTrace类似，利用了JVM的Attach机制实现。

  ```shell
  # 假设目标JVM进程号为'2343'
  ./sandbox.sh -p 2343
  ```
  
  如果输出
  
  ```shell
                         VERSION : 0.0.1.c
                            MODE : ATTACH
                     SERVER_ADDR : 0.0.0.0
                     SERVER_PORT : 59804
                  UNSAFE_SUPPORT : ENABLE
                    SANDBOX_HOME : /Users/luanjia/.opt/sandbox/lib/..
               SYSTEM_MODULE_LIB : /Users/luanjia/.opt/sandbox/lib/../module
                 USER_MODULE_LIB : ~/.sandbox-module;
             SYSTEM_PROVIDER_LIB : /Users/luanjia/.opt/sandbox/lib/../provider
              EVENT_POOL_SUPPORT : ENABLE
     EVENT_POOL_PER_KEY_IDLE_MIN : 50
     EVENT_POOL_PER_KEY_IDLE_MAX : 100
    EVENT_POOL_PER_KEY_TOTAL_MAX : 2000
                EVENT_POOL_TOTAL : 6000
  ```

  则说明启动成功，沙箱已经顺利植入了目标JVM中，并完成了底层端口的打开和所有模块的加载。

- **AGENT方式启动**  
  有些时候我们需要沙箱工作在应用代码加载之前，或者一次性渲染大量的类、加载大量的模块。这就需要启用到AGENT的启动方式，此时如果用ATTACH方式加载，可能会引起目标JVM的卡顿或停顿（GC）
  
  假设SANDBOX被安装在了<span style="color:#9E0000">**/Users/luanjia/.opt/sandbox**</span>，需要在JVM启动参数中增加上
  
  ```shell
  -javaagent:/Users/luanjia/.opt/sandbox/lib/sandbox-agent.jar
  ```
  
  这样沙箱将会伴随着JVM启动而主动启动并加载对应的沙箱模块。

### 工程结构介绍

- **应用目录结构**

  ```shell
  ./sandbox/
      +--bin/
      |   +--sandbox.sh
      |
      +--cfg/
      |   +--sandbox-logback.xml
      |   +--sandbox.properties
      |   `--version
      |
      +--lib/
      |   +--sandbox-agent.jar
      |   +--sandbox-core.jar
      |   `--sandbox-spy.jar
      |
      +--provider/
      |.  `--sandbox-mgr-provider.jar
      |
      `--module/
        `--sandbox-mgr-module.jar
  ```

- **关键文件说明**

  - <span style="color:#9E0000">**./sandbox/bin/sandbox.sh**</span>  
    沙箱的客户端脚本，用于启动、管理沙箱
    
  - <span style="color:#9E0000">**./sandbox/cfg/**</span>    
    沙箱配置文件存放目录，里面存放了沙箱的所有配置文件
    
     - <span style="color:#9E0000">**./sandbox/cfg/version**</span>  
       存放沙箱容器的版本号，当你不确定当前容器的版本的时候可以通过这个文件进行核对
     
     - <span style="color:#9E0000">**./sandbox/cfg/sandbox.properties**</span>  
       存放沙箱容器的配置信息，配置文件只会在沙箱容器启动的时候加载一次。他的详细配置解释可以单独见[**配置文件解释**](#配置文件解释)
     
     - <span style="color:#9E0000">**./sandbox/cfg/sandbox-logback.xml**</span>  
       沙箱容器选用[**Logback**](https://logback.qos.ch)作为他的日志框架，所以这里开放日志配置文件允许进行个性化的日志配置

  - <span style="color:#9E0000">**./sandbox/lib/**</span>    
    沙箱主程序的库包目录，这里存放的是沙箱工程的主程序，不能随意的删除、改名和移动！
    
     |文件名|作用说明|
     |---|---|
     |sandbox-agent.jar|沙箱启动代理|
     |sandbox-core.jar|沙箱内核|
     |sandbox-spy.jar|沙箱间谍库，用于提供插桩埋点的间谍类|

### 日志目录结构

沙箱采用的是Logback日志组件来完成日志记录，日志文件默认写入到<span style="color:#9E0000">**${HOME}/logs/sandbox/sandbox.log**</span>文件中，如果你有需要也可以通过调整sandbox-logback.xml文件进行修改日志输出配置。

### 运行时文件

沙箱启动后将会创建一个隐藏文件<span style="color:#9E0000">**${HOME}/.sandbox.token**，这个文件将完成目标JVM进程和沙箱客户端进程一些信息的交互


### 沙箱的模块目录

沙箱拥有两个加载模块的目录，用途各自不一

- <span style="color:#9E0000">**./sandbox/module/**</span>    

  沙箱系统模块目录，由配置项<span style="color:#00008D">**system_module**</span>进行定义。用于存放沙箱通用的管理模块，比如用于沙箱模块管理功能的module-mgr模块，未来的模块运行质量监控模块、安全校验模块也都将存放在此处，跟随沙箱的发布而分发。

  系统模块不受**刷新**、**强制刷新**功能的影响，只有**容器重置**能让沙箱重新加载系统模块目录下的所有模块。

- <span style="color:#9E0000">**${HOME}/.sandbox-module/**</span>

  沙箱用户模块目录，由配置项<span style="color:#00008D">**user_module**</span>进行定义。一般用于存放用户自研的模块。自研的模块经常要面临频繁的版本升级工作，当需要进行模块动态热插拔替换的时候，可以通过刷新或强刷新来完成重新加载。

### 沙箱模块

- 所有的沙箱模块都可以被设计成为热插拔
- 一个JAR包下可以申明多个模块，模块需要符合Java SPI规范，要求
    - 必须拥有publish的无参构造函数
    - 必须实现com.alibaba.jvm.sandbox.api.Module接口
    - 必须完成META-INF/services/com.alibaba.jvm.sandbox.api.Module文件中的注册（Java SPI规范要求）
- 同一个JAR包所声明的所有模块共享同一个ModuleClassLoader
- 模块一共有四种状态
    - **加载**  
      模块被沙箱正确加载，沙箱将会允许模块正常申请HTTP、WEBSOCKET等资源

    - **卸载**  
      沙箱不会再看到改模块，之前给该模块分配的所有资源都将会被回收，包括模块已经侦听事件的类都将会被移除掉侦听插桩，干净利落不留后遗症。

    - **激活**  
      模块加载成功后默认是冻结状态，需要代码主动进行激活。模块只有在激活状态下才能监听到沙箱事件

    - **冻结**  
      模块进入到冻结状态之后，之前侦听的所有沙箱事件都将被屏蔽。需要注意的是，冻结的模块不会退回事件侦听的代码插桩，只有delete()、wathcing()或者模块被卸载的时候插桩代码才会被清理。

### 配置文件解释

#### 配置解释表

|配置项|说明|
|---:|---|
|system_module|系统模块本地路径|
|user_module|用户模块本地路径|
|provider|容器服务提供本地路径|
|server.ip|容器HTTP服务IP|
|server.port|容器HTTP服务端口|
|unsafe.enable|是否增强JDK自带类|
|event.pool.enable|是否启用事件对象池|
|event.pool.max.total|整个事件池最大容量|
|event.pool.min.idle.per.event|事件池每个事件最小空闲容量|
|event.pool.max.idle.per.event|事件池每个事件最大空闲容量|
|event.pool.max.total.per.event|获取事件池每个事件最大容量|

#### 重点配置解释

- <span style="color:#00008D">**user_module**</span>

  用户模块本地路径是一个多值通配符表达式，如果用户模块散落在本地多个不同的路径下，可以通过配置多个路径（`;`分割），亦或者可以配置通配符表达式。
  
  例如，我们存在一种部署场景，多个用户模块在不同的路径上。
  
  ```shell
  # LOGGING_MODULE
  /home/upload/logging/jvm-sandbox-module/logging-module.jar
  
  # GREYS_MODULE
  /home/upload/greys/jvm-sandbox-module/greys-module.jar
  
  # MKAGENT_MODULE
  /home/upload/mkagent/jvm-sandbox-module/mkagent.jar
  ```
  
  - **使用多值配置：`;`分割**  
    <span style="color:#00008D">**user_module**</span>=/home/upload/logging/jvm-sandbox-module/logging-module.jar;/home/upload/greys/jvm-sandbox-module/greys-module.jar;/home/upload/mkagent/jvm-sandbox-module/mkagent.jar;
  
  - **使用通配符配置**  
    <span style="color:#00008D">**user_module**</span>=/home/upload/\*/jvm-sandbox-module/\*.jar
  
  以上两种配置都可以正确匹配到所期望三个模块的路径  

- <span style="color:#00008D">**unsafe.enable**</span>
  
  控制容器是否能让模块增强JDK自带的类，默认值为`FALSE`，即不允许增强JDK自带的类。但实际配置中，在自带的配置文件里，我主动将值配置为`TRUE`，将这个控制权交给USER_MODULE进行控制。

  |配置值|说明|
  |---:|---|
  |**TRUE**|允许增强JDK自带类|
  |**FALSE**|不允许增强JDK自带类|

- <span style="color:#00008D">**event.pool.enable**</span>

  控制容器是否启用事件对象池，启用对象池之后，容器将会占用一定的持久代内存，但换来的是新生代压力的降低和整体性能吞吐的提升。
  
  如果沙箱容器产生的事件数量不多，可以选择关闭对象池换来更小的内存开销。但如果预期中就会产生大量的事件，则强烈建议打开。
  
  |配置值|说明|
  |---:|---|
  |**TRUE**|激活事件对象池|
  |**FALSE**|禁用事件对象池|

### 命令说明

**sandbox.sh**是整个沙箱的主要操作客户端，通过HTTP协议来完成通讯，所以要求Linux系统必须安装curl命令。

> 目前我使用的是BASH来实现，当然如果你有兴趣也可以自己用Python写一个脚本来实现玩玩～

- `-h`：输出帮助信息
  
- `-p`：指定目标JVM进程号
  
  操作的时候你只需要指定对应的JVM进程号即可，不用关心底层绑定的沙箱HTTP端口，sandbox.sh脚本会帮你搞定这件事

- `-v`：输出加载到目标JVM中的沙箱版本信息

- `-l`：列出目标JVM沙箱中已经加载的模块

- `-F`：强制刷新用户模块

  沙箱容器在强制刷新的时候，首先会卸载当前所有已经被加载的模块，然后再重新对**用户模块**进行加载
  
  - 首先卸载掉所有已加载的用户模块，然后再重新进行加载

  - 模块卸载时将会释放掉沙箱为模块所有开启的资源
     - 模块打开的**HTTP链接**
     - 模块打开的**WEBSOCKET链接**
     - 模块打开所在的**ModuleClassLoader**
     - 模块进行的**事件插桩**
  - 当任何一个模块加载失败时，忽略该模块，继续加载其他可加载的模块
  
  需要强调的是，**sandbox.properties**不会被重新加载
  
- `-f`：刷新用户模块

  刷新用户模块，与**强制刷新用户模块**不同的地方是，普通刷新会遍历**用户模块**下所有发生改变的模块文件，当且仅对发生变化的文件进行重新加载操作。
  
  |变化状态|刷新动作|
  |---|---|
  |删除|卸载模块|
  |新增|加载模块|
  |更新|先卸载，再加载模块|
  
  卸载模块的时候会释放沙箱为模块所开启的资源（同强制刷新）
  
  同样的是，**sandbox.properties**不会被重新加载
  
- `-R`：沙箱模块重置

  沙箱模块重置的时候将会强制刷新所有的模块，包括**用户模块**和**系统模块**。
  
  同样的是，**sandbox.properties**不会被重新加载
  
- `-u`：卸载指定模块

  卸载指定模块，支持通配符表达式子。卸载模块不会区分系统模块和用户模块，所有模块都可以通过这个参数完成卸载，所以切记不要轻易卸载**module-mgr**，否则你将失去模块管理功能，不然就只能`-R`来恢复了。
  
  > **EXAMPLE**
  > 
  > ```
  > # 目标JVM进程号为4321，需要卸载的模块名为`debug-module`
  > ./sandbox.sh -p 4321 -u 'debug-module'
  >
  > # 也可以使用通配符
  > ./sandbox.sh -p 4321 -u 'debug-*'
  > ```
  
- `-a`：激活模块

  模块激活后才能受到沙箱事件
  
- `-A`：冻结模块

  模块冻结后将感知不到任何沙箱事件，但对应的代码插桩还在。
  
- `-m`：查看模块详细信息

  模块名需要精确匹配，不支持通配符。
  
  > **EXAMPLE**
  >
  > ```
  > # 目标JVM进程号为4321，需要观察的模块名为`module-mgr`
  > ./sandbox.sh -p 4321 -m 'module-mgr'
  >       ID : module-mgr
  >  VERSION : 0.0.1
  >   AUTHOR : luanjia@taobao.com
  > JAR_FILE : /Users/luanjia/.opt/sandbox/lib/../module/sandbox-mgr-module.jar
  >    STATE : FROZEN
  >     MODE : {AGENT,ATTACH}
  >    CLASS : class com.albaba.jvm.sandbox.module.mgr.ModuleMgrModule
  >   LOADER : ModuleClassLoader[crc32=1721245995;file=/Users/luanjia/opt/sandbox/lib/../module/sandbox-mgr-module.jar;]
  >     cCnt : 0
  >     mCnt : 0
  >```
  
    


