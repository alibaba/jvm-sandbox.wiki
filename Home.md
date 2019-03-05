![BANNER](./img/BANNER.png)

# JVM沙箱容器，一种JVM的非侵入式运行期AOP解决方案

在WIKI中我们将会系统的向你介绍JVM-SANDBOX（以下简称沙箱）的安装、使用和配置，并从一个简单的模块开发开始到深入沙箱内核并成为这个开源项目贡献者的一员。

文章将会从**使用者**、**模块研发者**和**沙箱贡献者**三个角色完整的介绍沙箱

## 使用者

- [安装沙箱](##安装沙箱)
- [配置沙箱](##配置沙箱)
- [常见问题](##常见问题)

## 模块研发者

- [沙箱事件介绍](##沙箱事件介绍)
- [模块工程介绍](##模块工程介绍)
- [模块编写初级](##模块编写初级)：修复一个损坏的“钟”
- [模块编写中级](##模块编写中级)：无敌破坏王
- API说明
  - [Module](#未完待续)
  - [EventListener](#未完待续)
  - [AdviceListener](#未完待续)
  - [ModuleEventWatcher](#未完待续)

## 沙箱贡献者

- [编译沙箱]()
- [编写测试用例]()
- [提交你的第一个PR]()
- [沙箱核心工作原理]()
- [沙箱版本发布说明]()

## 历史文章

- [快速开始](./QUICK-START)
- [安装和配置](./INSTALL-and-CONFIG)
- [第一个模块](./FIRST-MODULE)
- [发布日志](./RELEASE-NOTES)

## 联系我们

JVM沙箱偏向于底层产品，受众面比较窄，问题反馈沟通很可能会因为各种原因造成不及时。所以我们建立了一个钉钉小群，方便大家在这里进行沟通。 **“JVM-SANDBOX交流群”** 钉钉群号：11778183

![钉钉群名片](./img/dingding_card.png)

## 安装沙箱

### 环境要求

1. JDK[6,11]
2. Linux／UNIX／MacOS；暂不支持Windows，主要是一些脚本需要改造

### 本地安装
1. 首先需要[**下载**](http://ompc.oss-cn-hangzhou.aliyuncs.com/jvm-sandbox/release/sandbox-stable-bin.zip)最新稳定版本
2. 下载完成并解压之后，在sandbox目录下执行安装脚本<span style="color:#9E0000">**./install-local.sh -p /Users/luanjia/pe**</span>，-p指定沙箱的安装目录。如若不指定，默认的安装目录是<span style="color:#9E0000">**${HOME}/.opt**</span>

   ```shell
   cd sandbox
   ./install-local.sh
   ```
1. 成功安装会有以下输出。安装指定安装目录之后，沙箱脚本的工作目录将为你所指定的安装目录。
   
   ```shell
   VERSION=1.2.0
   PATH=/Users/luanjia/pe/sandbox
   install sandbox successful.
   ```

### 启动沙箱

沙箱有两种启动方式：`ATTACH`和`AGENT`

#### ATTACH方式启动

即插即用的启动模式，可以在不重启目标JVM的情况下完成沙箱的植入。原理和GREYS、BTrace类似，利用了JVM的Attach机制实现。

```shell
# 假设目标JVM进程号为'2343'
./sandbox.sh -p 2343
```

如果输出

```shell
                    NAMESPACE : default
                      VERSION : 1.2.0
                         MODE : ATTACH
                  SERVER_ADDR : 0.0.0.0
                  SERVER_PORT : 55756
               UNSAFE_SUPPORT : ENABLE
                 SANDBOX_HOME : /Users/luanjia/pe/sandbox
            SYSTEM_MODULE_LIB : /Users/luanjia/pe/sandbox/module
              USER_MODULE_LIB : ~/.sandbox-module;
          SYSTEM_PROVIDER_LIB : /Users/luanjia/pe/sandbox/provider
           EVENT_POOL_SUPPORT : DISABLE
```

则说明启动成功，沙箱已经顺利植入了目标JVM中，并完打开了HTTP端口`55756`，完成系统模块**sandbox-mgr-module.jar** 的加载。

#### AGENT方式启动

有些时候我们需要沙箱工作在应用代码加载之前，或者一次性渲染大量的类、加载大量的模块，此时如果用ATTACH方式加载，可能会引起目标JVM的卡顿或停顿（GC），这就需要启用到AGENT的启动方式。

假设SANDBOX被安装在了<span style="color:#9E0000">**/Users/luanjia/pe/sandbox**</span>，需要在JVM启动参数中增加上

```shell
-javaagent:/Users/luanjia/pe/sandbox/lib/sandbox-agent.jar
```

这样沙箱将会伴随着JVM启动而主动启动并加载对应的沙箱模块。

##配置沙箱

JVM-Sandbox是即插即用的，本身并不需要特别的配置。为了更好地使用JVM-Sandbox和管理模块，配置上做了一些约定和规范。—— “道路千万条,安全第一条，使用不规范，亲人两行泪”

### 沙箱结构介绍

#### 应用目录结构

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

#### 关键文件说明

- <span style="color:#9E0000">**./sandbox/bin/sandbox.sh**</span>  
  沙箱的客户端脚本，用于启动、管理沙箱
  
- <span style="color:#9E0000">**./sandbox/cfg/**</span>    
  沙箱配置文件存放目录，里面存放了沙箱的所有配置文件
  
    - <span style="color:#9E0000">**./sandbox/cfg/version**</span>  
      存放沙箱容器的版本号，当你不确定当前容器的版本的时候可以通过这个文件进行核对
    
    - <span style="color:#9E0000">**./sandbox/cfg/sandbox.properties**</span>  
      存放沙箱容器的配置信息，配置文件只会在沙箱容器启动的时候加载一次。他的详细配置解释可以单独见[**配置文件解释**](###配置文件解释)
    
    - <span style="color:#9E0000">**./sandbox/cfg/sandbox-logback.xml**</span>  
      沙箱容器选用[**Logback**](https://logback.qos.ch)作为他的日志框架，所以这里开放日志配置文件允许进行个性化的日志配置

- <span style="color:#9E0000">**./sandbox/lib/**</span>    
  沙箱主程序的库包目录，这里存放的是沙箱工程的主程序，不能随意的删除、改名和移动！
  
    |文件名|作用说明|
    |---|---|
    |sandbox-agent.jar|沙箱启动代理|
    |sandbox-core.jar|沙箱内核|
    |sandbox-spy.jar|沙箱间谍库，用于提供插桩埋点的间谍类|
    
#### 日志目录结构

沙箱采用的是Logback日志组件来完成日志记录，日志文件默认写入到<span style="color:#9E0000">**${HOME}/logs/sandbox/sandbox.log**</span>文件中，如果你有需要也可以通过调整sandbox-logback.xml文件进行修改日志输出配置。

#### 运行时文件

沙箱启动后将会创建一个隐藏文件<span style="color:#9E0000">**${HOME}/.sandbox.token**</span>，这个文件将完成目标JVM进程和沙箱客户端进程一些信息的交互.

#### 沙箱的模块目录

沙箱拥有两个加载模块的目录，用途各自不一

- <span style="color:#9E0000">**./sandbox/module/**</span>    

  沙箱系统模块目录，由配置项<span style="color:#00008D">**system_module**</span>进行定义。用于存放沙箱通用的管理模块，比如用于沙箱模块管理功能的module-mgr模块，未来的模块运行质量监控模块、安全校验模块也都将存放在此处，跟随沙箱的发布而分发。

  系统模块不受**刷新(-f)**、**强制刷新(-F)**功能的影响，只有**容器重置(-R)**能让沙箱重新加载系统模块目录下的所有模块。

- <span style="color:#9E0000">**${HOME}/.sandbox-module/**</span>

  沙箱用户模块目录，由sandbox.properties的配置项<span style="color:#00008D">**user_module**</span>进行定义，默认为${HOME}/.sandbox-module/。一般用于存放用户自研的模块。自研的模块经常要面临频繁的版本升级工作，当需要进行模块动态热插拔替换的时候，可以通过**刷新(-f)**或**强制刷新(-F)**来完成重新加载。
  
#### 沙箱模块

- 所有的沙箱模块都可以被设计成为热插拔
- 一个JAR包下可以申明多个模块，模块需要符合Java SPI规范，要求
    - 必须拥有publish的无参构造函数
    - 必须实现com.alibaba.jvm.sandbox.api.Module接口
    - 必须完成META-INF/services/com.alibaba.jvm.sandbox.api.Module文件中的注册（Java SPI规范要求）
    
    也可以通过依赖**sandbox-module-starter**来简化以上操作。
    
    ```xml
	<parent>
    	<groupId>com.alibaba.jvm.sandbox</groupId>
    	<artifactId>sandbox-module-starter</artifactId>
    	<version>1.2.0</version>
	</parent> 
	```

- 同一个JAR包所声明的所有模块共享同一个`ModuleJarClassLoader`
- 模块一共有四种状态
    - **加载**  
      模块被沙箱正确加载，沙箱将会允许模块进行命令相应、代码插桩等动作

    - **卸载**  
      沙箱不会再看到该模块，之前给该模块分配的所有资源都将会被回收，包括模块已经侦听事件的类都将会被移除掉侦听插桩，干净利落不留后遗症

    - **激活**  
      模块加载成功后默认是冻结状态，需要代码主动进行激活。模块只有在激活状态下才能监听到沙箱事件

    - **冻结**  
      模块进入到冻结状态之后，之前侦听的所有沙箱事件都将被屏蔽。需要注意的是，冻结的模块不会退回事件侦听的代码插桩，只有delete()、wathcing()或者模块被卸载的时候插桩代码才会被清理
      
### 配置文件解释

#### 配置表

配置文件：./cfg/sandbox.properties

|配置项|说明|默认值|
|---:|---|---|
|system_module|系统模块本地路径|./module|
|provider|强化服务提供包本地路径|./provider|
|user_module|用户模块本地路径|~/.sandbox-module|
|server.ip|沙箱HTTP服务IP|0.0.0.0|
|server.port|沙箱HTTP服务端口|0（随机端口）|
|unsafe.enable|是否允许增强JDK自带类|false|

配置文件只会在沙箱第一次启动的时候加载，**刷新(-f)**、**强制刷新(-F)**和**重置(-R)**都不会让配置文件重新生效。如果希望配置文件重新生效，需要**关闭(-S)**容器，重新再次加载。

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
  
### 命令说明

> `sandbox.sh`是整个沙箱的主要操作客户端，通过HTTP协议来完成通讯，所以要求Linux系统必须安装curl命令。目前我使用的是BASH来实现，当然如果你有兴趣也可以自己用Python写一个脚本来实现玩玩～

- `-h`：输出帮助信息
  
- `-p`：指定目标JVM进程号
  
   操作的时候你只需要指定对应的JVM进程号即可，不用关心底层绑定的沙箱HTTP端口，sandbox.sh脚本会帮你搞定这件事

- `-v`：输出加载到目标JVM中的沙箱版本信息

- `-l`：列出目标JVM沙箱中已经加载的模块

- `-F`：强制刷新用户模块

   沙箱容器在强制刷新的时候，首先会卸载当前所有已经被加载的**用户模块**，然后再重新对**用户模块**进行加载
  
   - 首先卸载掉所有已加载的用户模块，然后再重新进行加载

   - 模块卸载时将会释放掉沙箱为模块所有开启的资源
     - 模块打开的**HTTP链接**
     - 模块打开的**WEBSOCKET链接**
     - 模块打开所在的**ModuleClassLoader**
     - 模块进行的**事件插桩**
   - 当任何一个模块加载失败时，忽略该模块，继续加载其他可加载的模块
  
- `-f`：刷新用户模块

   刷新用户模块，与**强制刷新用户模块**不同的地方是，普通刷新会遍历**用户模块**下所有发生改变的模块文件，当且仅对发生变化的文件进行重新加载操作。
  
   |模块文件变化|刷新动作|
   |---|---|
   |删除|卸载模块|
   |新增|加载模块|
   |更新|先卸载，再加载模块|
  
   卸载模块的时候会释放沙箱为模块所开启的资源（同强制刷新），**sandbox.properties**不会被重新加载
  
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
   > # 目标JVM进程号为4321，需要观察的模块名为`sandbox-module-mgr`
   > ./sandbox.sh -p 4321 -m 'sandbox-module-mgr'
   >       ID : sandbox-module-mgr
   >  VERSION : 0.0.1
   >   AUTHOR : luanjia@taobao.com
   > JAR_FILE : /Users/luanjia/.opt/sandbox/lib/../module/sandbox-mgr-module.jar
   >    STATE : FROZEN
   >     MODE : {AGENT,ATTACH}
   >    CLASS : class com.albaba.jvm.sandbox.module.mgr.ModuleMgrModule
   >   LOADER : ModuleJarClassLoader[crc32=1721245995;file=/Users/luanjia/opt/sandbox/lib/../module/sandbox-mgr-module.jar;]
   >     cCnt : 0
   >     mCnt : 0
   >```
  
- `-d`：模块自定义命令

   在模块中可以通过对方法标记`@Command`注释，让`sandbox.sh`可以将自定义命令传递给被标记的方法。

   ```java
   @Information(id = "sandbox-info", version = "0.0.4", author = "luanjia@taobao.com")
   public class InfoModule implements Module {

       @Command("version")
       public void version(final PrintWriter writer) throws IOException {
           // ...
       }

   }
   ```

   此时对应过来的`-d`命令参数为：`-d sandbox-info/version`即可指定到这个方法。
 
##常见问题

###问题一：JDK版本低于1.6
###问题二：当前用户没有admin权限

##沙箱事件介绍

> 在JVM-Sandbox的世界观中，任何一个Java方法的调用都可以分解为`BEFORE`、`RETURN`和`THROWS`三个环节，由此在三个环节上引申出对应环节的`事件探测`和`流程控制机制`

- <span style="color:#00008D">**BEFORE事件**</span>：执行方法体之前被调用
- <span style="color:#00008D">**RETURN事件**</span>：执行方法体返回之前被调用
- <span style="color:#00008D">**THROWS事件**</span>：执行方法体抛出异常之前被调用

> 为了记录代码调用行记录，增加了一个LineEvent

- <span style="color:#00008D">**LINE事件**</span>：方法行被执行后调用，目前仅记录行号

> CALL事件系列是从GREYS中衍生过来的事件，它描述了一个方法内部，调用其他方法的过程。整个过程可以被描述成为三个阶段

- <span style="color:#00008D">**CALL_BEFORE事件**</span>：一个方法被调用之前
- <span style="color:#00008D">**CALL_RETURN事件**</span>：一个方法被调用正常返回之后
- <span style="color:#00008D">**CALL_THROWS事件**</span>：一个方法被调用抛出异常之后

> 监听foo方法的BEFORE、RETURN、THROWS、LINE、CALL_BEFORE、CALL_RETURN、CALL_THROWS事件

```java
void foo(){
	// BEFORE-EVENT
	try {

   		/*
   	 	* do something...
   	 	*/
    	try{
    	    //LINE-EVENT
    	    //CALL_BEFORE-EVENT
    		a();
    		//CALL_RETURN-EVENT
    	} catch (Throwable cause) {
    		// CALL_THROWS-EVENT
		}
		//LiNE-EVENT
    	// RETURN-EVENT
    	return;

	} catch (Throwable cause) {
    	// THROWS-EVENT
	}
}
```

> 严格意义上，`IMMEDIATELY_RETURN`和`IMMEDIATELY_THROWS`不是事件，他们是`流程控制机制`，由com.alibaba.jvm.sandbox.api.ProcessControlException的throwReturnImmediately(Object)和throwThrowsImmediately(Throwable)触发，完成对方法的流程控制

- <span style="color:#00008D">**IMMEDIATELY_RETURN**</span>：立即调用:RETURN事件
- <span style="color:#00008D">**IMMEDIATELY_THROWS**</span>：立即调用:THROWS事件

```
                                        +-------+
                                        |       |
 +========+  <return>             +========+    | <return immediately>
 |        |  <return immediately> |        |    |
 | BEFORE |---------------------->| RETURN |<---+
 |        |                       |        |
 +========+                       +========+
     |                              |    ^
     |         <throws immediately> |    |
     |                              |    | <return immediately>
     |                              v    |
     |                            +========+
     |                            |        |
     +--------------------------->| THROWS |<---+
                    <throws>      |        |    |
        <throws immediately>      +========+    | <throws immediately>
                                        |       |
                                        +-------+
```

## 模块工程介绍

### 模块生命周期

模块生命周期类型有`模块加载`、`模块卸载`、`模块激活`、`模块冻结`、`模块加载完成`五个状态。

- <span style="color:#00008D">**模块加载**</span>：创建ClassLoader，完成模块的加载
- <span style="color:#00008D">**模块卸载**</span>：模块增强的类会重新load，去掉增强的字节码
- <span style="color:#00008D">**模块激活**</span>：模块被激活后，模块所增强的类将会被激活，所有`com.alibaba.jvm.sandbox.api.listener.EventListener`将开始收到对应的事件
- <span style="color:#00008D">**模块冻结**</span>：模块被冻结后，模块所持有的所有`com.alibaba.jvm.sandbox.api.listener.EventListener`将被静默，无法收到对应的事件。需要注意的是，模块冻结后虽然不再收到相关事件，但沙箱给对应类织入的增强代码仍然还在。
- <span style="color:#00008D">**模块加载完成**</span>：模块加载已经完成，这个状态是为了做日志处理，本身不会影响模块变更行为

模块可以通过实现`com.alibaba.jvm.sandbox.api.ModuleLifecycle`接口，对模块生命周期进行控制，接口中的方法：

- <span style="color:#00008D">**onLoad**</span>：模块开始加载之前调用
- <span style="color:#00008D">**onUnload**</span>：模块开始卸载之前调用
- <span style="color:#00008D">**onActive**</span>：模块被激活之前调用，抛出异常将会是阻止模块被激活的唯一方式
- <span style="color:#00008D">**onFrozen**</span>：模块被冻结之前调用，抛出异常将会是阻止模块被冻结的唯一方式

###生命周期实例
[DebugLifeCycleModule.java](https://github.com/alibaba/jvm-sandbox/blob/master/sandbox-debug-module/src/main/java/com/alibaba/jvm/sandbox/module/debug/DebugLifeCycleModule.java)

##模块编写初级


###一个损坏的钟

我们定义了一个钟，期望可以实现每隔一定的时间进行报时。

```java
package com.taobao.demo;

/**
 * 报时的钟
 */
public class Clock {

    // 日期格式化
    private final java.text.SimpleDateFormat clockDateFormat
            = new java.text.SimpleDateFormat("yyyy-MM-dd HH:mm:ss");

    /**
     * 状态检查
     */
    final void checkState() {
        throw new IllegalStateException("STATE ERROR!");
    }

    /**
     * 获取当前时间
     *
     * @return 当前时间
     */
    final java.util.Date now() {
        return new java.util.Date();
    }

    /**
     * 报告时间
     *
     * @return 报告时间
     */
    final String report() {
        checkState();
        return clockDateFormat.format(now());
    }

    /**
     * 循环播报时间
     */
    final void loopReport() throws InterruptedException {
        while (true) {
            try {
                System.out.println(report());
            } catch (Throwable cause) {
                cause.printStackTrace();
            }
            Thread.sleep(1000);
        }
    }

    public static void main(String... args) throws InterruptedException {
        new Clock().loopReport();
    }

}
```

#### 运行代码

很明显，这个钟的实现有问题，运行起来没有正确的报时，但却一直在报异常！

```shell
java.lang.IllegalStateException: STATE ERROR!
    at com.taobao.demo.Clock.checkState(Clock.java:16)
    at com.taobao.demo.Clock.report(Clock.java:34)
    at com.taobao.demo.Clock.loopReport(Clock.java:44)
    at com.taobao.demo.Clock.main(Clock.java:53)
java.lang.IllegalStateException: STATE ERROR!
    at com.taobao.demo.Clock.checkState(Clock.java:16)
    at com.taobao.demo.Clock.report(Clock.java:34)
    at com.taobao.demo.Clock.loopReport(Clock.java:44)
    at com.taobao.demo.Clock.main(Clock.java:53)
java.lang.IllegalStateException: STATE ERROR!
    at com.taobao.demo.Clock.checkState(Clock.java:16)
    at com.taobao.demo.Clock.report(Clock.java:34)
    at com.taobao.demo.Clock.loopReport(Clock.java:44)
    at com.taobao.demo.Clock.main(Clock.java:53)
```

#### 问题分析

问题出在了checkState()方法上，这个方法中抛出了异常。接下来我们通过构建一个沙箱模块作为例子，修复这个损坏的钟！

#### 解决方案

如果能直接修改checkState()方法的执行逻辑，让其不再抛异常，而是直接返回，那么一切就迎刃而解。但如何在不修改目标代码、不重启目标应用的情况下实现这个功能呢？

### 编写一个模块修复损坏的钟

创建一个Java工程`clock-tinker`

假设用的是MAVEN，这里通过将**parent**指向**sandbox-module-starter**来简化我们的配置工作

```xml
<parent>
    <groupId>com.alibaba.jvm.sandbox</groupId>
    <artifactId>sandbox-module-starter</artifactId>
    <version>1.2.0</version>
</parent> 
```

#### 编写模块代码

```java

package com.alibaba.jvm.sandbox.demo;

import com.alibaba.jvm.sandbox.api.Information;
import com.alibaba.jvm.sandbox.api.Module;
import com.alibaba.jvm.sandbox.api.ProcessController;
import com.alibaba.jvm.sandbox.api.annotation.Command;
import com.alibaba.jvm.sandbox.api.listener.ext.Advice;
import com.alibaba.jvm.sandbox.api.listener.ext.AdviceListener;
import com.alibaba.jvm.sandbox.api.listener.ext.EventWatchBuilder;
import com.alibaba.jvm.sandbox.api.resource.ModuleEventWatcher;
import org.kohsuke.MetaInfServices;

import javax.annotation.Resource;

@MetaInfServices(Module.class)
@Information(id = "broken-clock-tinker")
public class BrokenClockTinkerModule implements Module {

    @Resource
    private ModuleEventWatcher moduleEventWatcher;

    @Command("/repairCheckState")
    public void repairCheckState() {

        new EventWatchBuilder(moduleEventWatcher)
                .onClass("com.taobao.demo.Clock")
                .onBehavior("checkState")
                .onWatch(new AdviceListener() {

                    /**
                     * 拦截{@code com.taobao.demo.Clock#checkState()}方法，当这个方法抛出异常时将会被
                     * AdviceListener#afterThrowing()所拦截
                     */
                    @Override
                    protected void afterThrowing(Advice advice) throws Throwable {
                        
                        // 在此，你可以通过ProcessController来改变原有方法的执行流程
                        // 这里的代码意义是：改变原方法抛出异常的行为，变更为立即返回；void返回值用null表示
                        ProcessController.returnImmediately(null);
                    }
                });

    }

}
```

     
##### 编译部署`clock-tinker`模块
    
1. 运行命令完成打包

    ```
    mvn clean package
    ```

1. 将打好的包复制到用户模块目录下

    ```
    cp target/clock-tinker-1.0-SNAPSHOT-jar-with-dependencies.jar ~/.sandbox-module/
    ```

1. 下载并安装最新版本沙箱：

    - 下载地址：https://ompc.oss.aliyuncs.com/jvm-sandbox/release/sandbox-stable-bin.zip

    - 执行安装

      ```shell
      unzip sandbox-stable-bin.zip
      cd sandbox
      ```

1. 启动沙箱

    > 假设目标进程号：64229

    - **启动沙箱**

      ```shell
      ./sandbox.sh -p 64229
                        NAMESPACE : default
                          VERSION : 1.2.0
                             MODE : ATTACH
                      SERVER_ADDR : 0.0.0.0
                      SERVER_PORT : 56854
                   UNSAFE_SUPPORT : ENABLE
                     SANDBOX_HOME : /Users/vlinux/opt/sandbox
                SYSTEM_MODULE_LIB : /Users/vlinux/opt/sandbox/module
                  USER_MODULE_LIB : ~/.sandbox-module;
              SYSTEM_PROVIDER_LIB : /Users/vlinux/opt/sandbox/provider
               EVENT_POOL_SUPPORT : DISABLE
      ```

    - **查看模块**

      ```shell
      ./sandbox.sh -p 64229 -l
      broken-clock-tinker ACTIVE  LOADED  0  0  UNKNOW_VERSION  UNKNOW_AUTHOR
      sandbox-info        ACTIVE  LOADED  0  0  0.0.4           luanjia@taobao.com
      sandbox-module-mgr  ACTIVE  LOADED  0  0  0.0.2           luanjia@taobao.com
      sandbox-control     ACTIVE  LOADED  0  0  0.0.3           luanjia@taobao.com
      total=4
      ```  

    可以看到**broken-clock-tinker**模块已经正确被沙箱所加载
    
#### 修复clock#checkState()方法

> 接下来就是重头戏，如何在不影响目标应用的情况下，无声无息的修复这个故障！

触发**broken-clock-tinker**模块的**repairCheckState()**，让修复逻辑生效！

##### 执行命令：触发`BrokenClockTinkerModule#repairCheckState()`方法执行

```shell
./sandbox.sh -p 64229 -d 'broken-clock-tinker/repairCheckState'
```

##### 问题修复

过一会，模块生效完成，你就会发现原本一直抛异常的钟已经开始在刷新时间了，

```shell
java.lang.IllegalStateException: STATE ERROR!
    at com.taobao.demo.Clock.checkState(Clock.java:16)
    at com.taobao.demo.Clock.report(Clock.java:34)
    at com.taobao.demo.Clock.loopReport(Clock.java:44)
    at com.taobao.demo.Clock.main(Clock.java:53)
java.lang.IllegalStateException: STATE ERROR!
    at com.taobao.demo.Clock.checkState(Clock.java:16)
    at com.taobao.demo.Clock.report(Clock.java:34)
    at com.taobao.demo.Clock.loopReport(Clock.java:44)
    at com.taobao.demo.Clock.main(Clock.java:53)
java.lang.IllegalStateException: STATE ERROR!
    at com.taobao.demo.Clock.checkState(Clock.java:16)
    at com.taobao.demo.Clock.report(Clock.java:34)
    at com.taobao.demo.Clock.loopReport(Clock.java:44)
    at com.taobao.demo.Clock.main(Clock.java:53)      
2018-10-23 22:31:39
2018-10-23 22:31:40
2018-10-23 22:31:41
2018-10-23 22:31:42
2018-10-23 22:31:43
2018-10-23 22:31:44
```

#### 恢复被修复的check()方法

 当你卸载掉JVM-SANDBOX时候，你就会发现原本已经被修复好的钟，又开始继续报错了。原因是原来通过**clock-tinker**模块修复的checkState()方法随着沙箱的卸载又恢复成原来错误的代码流程。

- **卸载沙箱**

   ```shell
   ./sandbox.sh -p 64229 -S
   jvm-sandbox[default] shutdown finished.
   ```

 - **故障继续**

   ```shell
   2018-10-23 23:44:10
   2018-10-23 23:44:11
   2018-10-23 23:44:12
   java.lang.IllegalStateException: STATE ERROR!
       at com.taobao.demo.Clock.checkState(Clock.java:16)
       at com.taobao.demo.Clock.report(Clock.java:34)
       at com.taobao.demo.Clock.loopReport(Unknown Source)
       at com.taobao.demo.Clock.main(Unknown Source)
   java.lang.IllegalStateException: STATE ERROR!
       at com.taobao.demo.Clock.checkState(Clock.java:16)
       at com.taobao.demo.Clock.report(Clock.java:34)
       at com.taobao.demo.Clock.loopReport(Unknown Source)
       at com.taobao.demo.Clock.main(Unknown Source)
   java.lang.IllegalStateException: STATE ERROR!
       at com.taobao.demo.Clock.checkState(Clock.java:16)
       at com.taobao.demo.Clock.report(Clock.java:34)
       at com.taobao.demo.Clock.loopReport(Unknown Source)
       at com.taobao.demo.Clock.main(Unknown Source)
   ```

### 如何调试模块

如何调试这一类的程序代码，可以参考GREYS项目中的一个ISSUES：[怎么调试啊？](https://github.com/oldmanpushcart/greys-anatomy/issues/96)

### 小结

在这个教程中给大家演示了如何利用沙箱的模块改变了原有方法的执行流程，这里涉及到了沙箱最核心的类**ModuleEventWatcher**，这个类的实现可以通过`@Resource`注释注入进来。

通过在`THROWS`事件环节的改变流程，可以让原本应该抛出异常的`checkState()`方法转变为正常返回值。你甚至可以窥探、篡改入参、返回值、抛出的异常等等，这些都将可以通过沙箱模块来实现。沙箱模块还能帮你实现很多有意思的功能，期待你的想象。

##模块编写中级

###无敌破坏王
[DebugTraceModule.java](https://github.com/alibaba/jvm-sandbox/blob/master/sandbox-debug-module/src/main/java/com/alibaba/jvm/sandbox/module/debug/DebugTraceModule.java)

## 所有自带例子

沙箱分发包中自带了实用工具的例子`./example/sandbox-debug-module.jar`，代码在沙箱的`sandbox-debug-module`模块，也是非常不错的实用工具和学习资料。

|例子|例子说明|
|---|:---|
|[DebugWatchModule.java](https://github.com/alibaba/jvm-sandbox/blob/master/sandbox-debug-module/src/main/java/com/alibaba/jvm/sandbox/module/debug/DebugWatchModule.java)|模仿GREYS的`watch`命令|
|[DebugTraceModule.java](https://github.com/alibaba/jvm-sandbox/blob/master/sandbox-debug-module/src/main/java/com/alibaba/jvm/sandbox/module/debug/DebugTraceModule.java)|模仿GREYES的`trace`命令|
|[DebugRalphModule.java](https://github.com/alibaba/jvm-sandbox/blob/master/sandbox-debug-module/src/main/java/com/alibaba/jvm/sandbox/module/debug/DebugRalphModule.java)|无敌破坏王，故障注入（延时、熔断、并发限流、TPS限流）|
|[LogExceptionModule.java](https://github.com/alibaba/jvm-sandbox/blob/master/sandbox-debug-module/src/main/java/com/alibaba/jvm/sandbox/module/debug/LogExceptionModule.java)|记录下你的应用都发生了哪些异常<br/>$HOME/logs/sandbox/debug/exception-monitor.log|
|[LogServletAccessModule.java](https://github.com/alibaba/jvm-sandbox/blob/master/sandbox-debug-module/src/main/java/com/alibaba/jvm/sandbox/module/debug/LogServletAccessModule.java)|记录下你的应用的HTTP服务请求<br/>$HOME/logs/sandbox/debug/servlet-access.log|