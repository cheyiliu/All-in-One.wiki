# 引子
* 问变量a的最后值是多少？
   ```
    	int a=0;
    	a = (++a)+(++a)+(++a)+(++a);
   ```

# 我的初步分析和验证
* 做了4次前缀++， 我认为的结论是： 1+2+3+4=10
* 验证
  * java，jdk1.7， 我的推测正确
  * c，gcc4.4.3，结果是11
  * c++，gcc4.4.3，结果是11

# 是不是有点懵了。。。
* ...

# 赶紧查资料吧
* C 语言标准对副作用和序列点的定义如下
   ```
Accessing a volatile object, modifying an object, modifying a file, or calling a function that does any of those operations are all side effects, which are changes in the state of the execution environment. Evaluation of an expression may produce side effects. At certain specified points in the execution sequence called sequence points, all side effects of previous evaluations shall be complete and no side effects of subsequent evaluations shall have taken place.
翻译如下：

访问易变对象，修改对象或文件，或者调用包含这些操作的函数都是副作用，它们都会改变执行环境的状态。计算表达式也会引起副作用。执行序列中某些特定的点被称为序列点。在序列点上，该点之前所有运算的副作用都应该结束，并且后继运算的副作用还没发生。
   ```

# ref
* http://blog.csdn.net/bnufq/article/details/8953465
* http://www.cnblogs.com/dong008259/archive/2011/12/14/2288068.html