![BANNER](./img/BANNER.png)
## 沙箱事件介绍

在沙箱的世界观中，任何一个Java方法的调用都可以分解为`BEFORE`、`RETURN`和`THROWS`三个环节，由此在三个环节上引申出对应环节的`事件探测`和`流程控制机制`

沙箱的方法分量大类：`流程控制类`和`执行探测类`

### 流程控制类事件

在流程控制类事件的处理回调中，我们除了可以探测到一个方法执行的三个环节之外，还可以修改入参、返回值和抛出的异常。甚至你还可以控制流程将原本要正常返回的方法改变为抛出你指定的异常，或者原本要抛出异常的方法变为返回你指定的值。

- **BEFORE事件**：执行方法体之前被调用
- **RETURN事件**：执行方法体返回之前被调用
- **THROWS事件**：执行方法体抛出异常之前被调用
- **IMMEDIATELY_RETURN**：立即调用:RETURN事件
- **IMMEDIATELY_THROWS**：立即调用:THROWS事件

严格意义上，`IMMEDIATELY_RETURN`和`IMMEDIATELY_THROWS`不是方法触发的事件，他们是`流程控制`过程中内部触发。正常使用过程中不需要单独对这两个事件进行处理。

> 流程控制类事件的声明周期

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

### 执行探测类事件

在执行探测类事件的处理回调中，我们可以感知到一个方法体内部运行的过程。在此类事件的回调中不允许改变方法执行的流程。

- **LINE事件**：方法中一行被执行之前，将会抛出行事件
- **CALL_BEFORE事件**：方法中调用另一个方法之前
- **CALL_RETURN事件**：方法中调用另一个方法之后，正常返回
- **CALL_THROWS事件**：方法中调用另一个方法之后，抛出异常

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

