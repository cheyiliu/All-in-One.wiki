# 目的
* 深入理解java，学习了解，本文记录一些个人认为有用的一些知识点


### 3.12 抛出异常和处理异常
* 如果在try语句块执行过程中没有异常抛出，程序那么就犹如没有使用try结构一样。(无任何性能损失)

### 3.14 同步
* Java虚拟机中的同步（Synchronization）基于进入和退出管程（Monitor）对象实现。无论是显式同步（有明确的monitorenter和monitorexit指令）还是隐式同步（依赖方法调用和返回指令实现的）都是如此。
* 在Java语言中，同步用的最多的地方可能是被synchronized修饰的同步方法。同步方法并不是由monitorenter和monitorexit指令来实现同步的，而是由方法调用指令读取运行时常量池中方法的ACC_SYNCHRONIZED标志来隐式实现的。


# 参考链接
* https://docs.oracle.com/javase/specs/index.html
* http://www.amazon.cn/%E5%9B%BE%E4%B9%A6/dp/B00H1FXTNM (有pdf)
* http://blog.csdn.net/column/details/jvm-principle.html (推荐，图解jvm)