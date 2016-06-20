### spi概念
> 我们系统里抽象的各个模块，往往有很多不同的实现方案，比如日志模块的方案，xml解析模块、jdbc模块的方案等。面向的对象的设计里，我们一般推荐模块之间基于接口编程，模块之间不对实现类进行硬编码。一旦代码里涉及具体的实现类，就违反了可拔插的原则，如果需要替换一种实现，就需要修改代码。

> 为了实现在模块装配的时候能不在程序里动态指明，这就需要一种服务发现机制。java spi就是提供这样的一个机制：为某个接口寻找服务实现的机制。有点类似IOC的思想，就是将装配的控制权移到程序之外，在模块化设计中这个机制尤其重要。

> 关键点，实现(impl)热插拔


### spi机制的约定：
* 在META-INF/services/目录中创建以接口全限定名命名的文件该文件内容为Api具体实现类的全限定名
* 使用ServiceLoader类动态加载META-INF中的实现类
* 如SPI的实现类为Jar则需要放在主程序classPath中
* Api具体实现类必须有一个不带参数的构造方法


### spi demo
* https://github.com/cheyiliu/SPIDemoAndroid


### 参考
* http://www.songjie.info/【原创】java-spi机制简介/
* http://www.tuicool.com/articles/rINr2m
* http://www.cnblogs.com/javaee6/p/3714719.html
* http://ivanzhangwb.github.io/blog/2012/06/01/java-spi/