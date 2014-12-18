# 继续看coco的内存管理
* 前面分析了coco的独特的内存管理方式-引用计数和auto-release-pool，现在是否可以很happy的敲代码而不用关心内存问题了呢？
* 答案自然是***NO***，auto-release-pool的实现依赖引用计数(pool在clear的时候，调用的是计数器的release)，而引用计数也仅仅通过retain/release对儿来增持和减少其引用计数。
程序猿是人啊，他有可能忘记了new/delete中的delete，那么同样的retain/release中的release也当然可能被忘记调用了。
* 咋办？且看coco提供的另一重保障-智能指针RefPtr


# 智能指针RefPtr
### 什么是智能指针
* 引用权威boost.org的描述吧
   ```
from http://www.boost.org/doc/libs/1_57_0/libs/smart_ptr/smart_ptr.htm
Smart pointers are objects which store pointers to dynamically allocated (heap) objects. 
They behave much like built-in C++ pointers except that they automatically delete 
the object pointed to at the appropriate time. Smart pointers are particularly useful 
in the face of exceptions as they ensure proper destruction of dynamically 
allocated objects. They can also be used to keep track of dynamically allocated objects
 shared by multiple owners.

Conceptually, smart pointers are seen as owning the object pointed to, 
and thus responsible for deletion of the object when it is no longer needed.

The smart pointer library provides six smart pointer class templates
(scoped_ptr, scoped_array, shared_ptr, shared_array, weak_ptr, intrusive_ptr)
They are examples of the "resource acquisition is initialization" idiom 
described in Bjarne Stroustrup's "The C++ Programming Language", 3rd edition, 
Section 14.4, Resource Management.
   ```
* 上面貌似很长，概括起来就两点有用
   1. 定义：智能指针是持有分配在堆上的对象的指针，并能在适当的时候销毁该指针指向的对象的对象。
   2. 思想：别看标准库提供了6种只能指针模版，但他们都是***RAII***思想的实现而已。
* RAII是什么？大家可参考下面ref中提到的*C++之RAII惯用法*。 简单理解就是：在对象的初始化(构造)时获得资源，在析构时释放资源，并利用栈变量生命期来使构造析构自然而然的发生，从而实现资源的自动管理。
* 提一提shared_ptr， 因为它和RefPtr有关系。shared_ptr的实现是基于计数器的。具体可查看ref中的'shared_ptr实现原理'
* 智能指针的用法举例， 请参考*ref*中的'sample of shared_ptr'


### 什么RefPtr
* 先看3.3final代码中的注释吧
   ```
 * Wrapper class which maintains a strong reference to a cocos2dx cocos2d::Ref* type object.
 * Similar in concept to a boost smart pointer.
 *
 * Enables the use of the RAII idiom with Cocos2dx objects and helps automate some of the more 
 * mundane tasks of pointer initialization and cleanup.
 *
 * The class itself is modelled on C++ 11 std::shared_ptr, and trys to keep some of the methods 
 * and functionality consistent with std::shared_ptr.
   ```   

* 概括下上面的注释
   * RefPtr，是沿用了RAII的思想的，以std::shared_ptr为原型的，维护着一个cocos2d::Ref* 类型的包装类。说白了RefPtr就是coco自己实现的智能指针。
### RefPtr源码查看
```
TODO
```

# ref
* smart_ptr介绍 https://github.com/cheyiliu/All-in-One/wiki/smart_ptr
* C++之RAII惯用法 http://blog.csdn.net/hunter8777/article/details/6327704
* shared_ptr实现原理 http://blog.csdn.net/weiwenhp/article/details/8707969
* sample of shared_ptr https://github.com/cheyiliu/test4c/blob/master/ref_count/TestObjRef.cpp
* sample of shared_ptr https://github.com/cheyiliu/test4c/blob/master/smart_ptr/shared_ptr.cpp
* http://cn.cocos2d-x.org/tutorial/show?id=1668