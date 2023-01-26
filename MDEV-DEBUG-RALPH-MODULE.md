![BANNER](./img/BANNER.png)

## 模块编写中级

### 无敌破坏王
[DebugTraceModule.java](https://github.com/alibaba/jvm-sandbox/blob/master/sandbox-debug-module/src/main/java/com/alibaba/jvm/sandbox/module/debug/DebugRalphModule.java)

> 等待完善


## 所有自带例子

沙箱分发包中自带了实用工具的例子`./example/sandbox-debug-module.jar`，代码在沙箱的`sandbox-debug-module`模块，也是非常不错的实用工具和学习资料。

|例子|例子说明|
|---|:---|
|[DebugWatchModule.java](https://github.com/alibaba/jvm-sandbox/blob/master/sandbox-debug-module/src/main/java/com/alibaba/jvm/sandbox/module/debug/DebugWatchModule.java)|模仿GREYS的`watch`命令|
|[DebugTraceModule.java](https://github.com/alibaba/jvm-sandbox/blob/master/sandbox-debug-module/src/main/java/com/alibaba/jvm/sandbox/module/debug/DebugTraceModule.java)|模仿GREYES的`trace`命令|
|[DebugRalphModule.java](https://github.com/alibaba/jvm-sandbox/blob/master/sandbox-debug-module/src/main/java/com/alibaba/jvm/sandbox/module/debug/DebugRalphModule.java)|无敌破坏王，故障注入（延时、熔断、并发限流、TPS限流）|
|[LogExceptionModule.java](https://github.com/alibaba/jvm-sandbox/blob/master/sandbox-debug-module/src/main/java/com/alibaba/jvm/sandbox/module/debug/LogExceptionModule.java)|记录下你的应用都发生了哪些异常<br/>$HOME/logs/sandbox/debug/exception-monitor.log|
|[LogServletAccessModule.java](https://github.com/alibaba/jvm-sandbox/blob/master/sandbox-debug-module/src/main/java/com/alibaba/jvm/sandbox/module/debug/LogServletAccessModule.java)|记录下你的应用的HTTP服务请求<br/>$HOME/logs/sandbox/debug/servlet-access.log|