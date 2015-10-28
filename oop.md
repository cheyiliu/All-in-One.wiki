# design pattern

### creation
* 本来创建一个对象很简单 new 调用构造方法就好了， 干嘛需要builder呢？ 说明这个类的内部属性比较复杂， 初始数据全部放到构成函数又很让人晕(比如，参数类型相同 参数又太多) 各种set方法又不能很好的配合(属性可能有依赖关系等)。。。
这时候就可以考虑用builder了。 类似导购将消费者直接带入主题，一步一步的帮你完成购买。我们通过builder，调用builder的方法一步步的实现构建。

### structure
* proxy, https://github.com/cheyiliu/All-in-One/blob/master/res/oop_design_pattern/Proxy%20Pattern.pptx

### behavior

# ref
* https://github.com/cheyiliu/test4java/tree/master/src/test/design/pattern


