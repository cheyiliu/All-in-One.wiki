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



### RefPtr源码分析
* 注意查看相关注释， 有一处TODO，不明觉厉
```

#ifndef __CC_REF_PTR_H__
#define __CC_REF_PTR_H__

#include "base/CCRef.h"
#include "base/ccMacros.h"
#include <type_traits>

NS_CC_BEGIN

/**
 * Utility/support macros. Defined to enable RefPtr<T> to contain types like 'const T' because we do not
 * regard retain()/release() as affecting mutability of state.
 */
#define CC_REF_PTR_SAFE_RETAIN(ptr)\
    \
    do\
    {\
        if (ptr)\
        {\//注释， 类型转换后retain，计数器+1
            const_cast<Ref*>(static_cast<const Ref*>(ptr))->retain();\
        }\
    \
    }   while (0);

#define CC_REF_PTR_SAFE_RELEASE(ptr)\
    \
    do\
    {\
        if (ptr)\
        {\//注释， 类型转换后retain，计数器-1
            const_cast<Ref*>(static_cast<const Ref*>(ptr))->release();\
        }\
    \
    }   while (0);

#define CC_REF_PTR_SAFE_RELEASE_NULL(ptr)\
    \
    do\
    {\
        if (ptr)\
        {\//注释， 类型转换后retain，计数器-1，并置空
            const_cast<Ref*>(static_cast<const Ref*>(ptr))->release();\
            ptr = nullptr;\
        }\
    \
    }   while (0);

/**
 * Wrapper class which maintains a strong reference to a cocos2dx cocos2d::Ref* type object.
 * Similar in concept to a boost smart pointer.
 *
 * Enables the use of the RAII idiom with Cocos2dx objects and helps automate some of the more 
 * mundane tasks of pointer initialization and cleanup.
 *
 * The class itself is modelled on C++ 11 std::shared_ptr, and trys to keep some of the methods 
 * and functionality consistent with std::shared_ptr.
 */
template <typename T> class RefPtr
{
public:
    
    inline RefPtr()
    :
        _ptr(nullptr)
    {//注释， 构造函数，无参，默认赋空
        
    }
    
    inline RefPtr(RefPtr<T> && other)
    {//注释， *移动*构造函数， c++11新特性。仅仅是_ptr拥有权的转移，转移之后_ptr被this拥有，other不再拥有。故计数器保持了不变(多了个owner，立马又少了个owner，持有者个数没变，即引用计数不变。)。
        _ptr = other._ptr;
        other._ptr = nullptr;//断开持有关系
    }

    inline RefPtr(T * ptr)
    :
        _ptr(const_cast<typename std::remove_const<T>::type*>(ptr))     // Const cast allows RefPtr<T> to reference objects marked const too.
    {//注释， 构造函数，ptr多了给owner，故需计数器+1
        CC_REF_PTR_SAFE_RETAIN(_ptr);
    }
    
    inline RefPtr(std::nullptr_t ptr)
    :
        _ptr(nullptr)
    {//注释， 构造函数，获得一个空的 ptr
        
    }
    
    inline RefPtr(const RefPtr<T> & other)
    :
        _ptr(other._ptr)
    {//注释， 拷贝构造函数，other._ptr的owner又多了一个，故引用计数+1
        CC_REF_PTR_SAFE_RETAIN(_ptr);
    }
    
    inline ~RefPtr()
    {//注释， 析构函数，这个owner挂了，计数器-1。
        CC_REF_PTR_SAFE_RELEASE_NULL(_ptr);
    }
    
    inline RefPtr<T> & operator = (const RefPtr<T> & other)
    {//注释， 操作符重载，release原来的，重新own一个新的
        if (other._ptr != _ptr)//this和other持有的_ptr如果本来就是同一个对象，就没必要下面的操作了。 操作了结果一样，浪费。
        {
            CC_REF_PTR_SAFE_RETAIN(other._ptr);//other的_ptr多了给新东家，故计数+1。且先retain是有原因滴，要是没上面的if，且_ptr的引用计数=1，先release的话就野指针了。。。
            CC_REF_PTR_SAFE_RELEASE(_ptr);//release原来的
            _ptr = other._ptr;
        }
        
        return *this;
    }
    
    inline RefPtr<T> & operator = (RefPtr<T> && other)
    {//注释， *移动*赋值运算符，c++11新特性。持有关系转移。计数器不变。类似移动构造函数。
        if (&other != this)
        {
            CC_REF_PTR_SAFE_RELEASE(_ptr);//release原来的
            _ptr = other._ptr;//重新own一个新的
            other._ptr = nullptr;//断开原来的持有关系
        }
        
        return *this;
    }
    
    inline RefPtr<T> & operator = (T * other)
    {//注释， 操作符重载，类比 inline RefPtr<T> & operator = (const RefPtr<T> & other)
        if (other != _ptr)
        {
            CC_REF_PTR_SAFE_RETAIN(other);
            CC_REF_PTR_SAFE_RELEASE(_ptr);
            _ptr = const_cast<typename std::remove_const<T>::type*>(other);     // Const cast allows RefPtr<T> to reference objects marked const too.
        }
        
        return *this;
    }
    
    inline RefPtr<T> & operator = (std::nullptr_t other)
    {//注释， 操作符重载，重新own了个空的，好吧，release并置空。
        CC_REF_PTR_SAFE_RELEASE_NULL(_ptr);
        return *this;
    }
    
    // Note: using reinterpret_cast<> instead of static_cast<> here because it doesn't require type info.
    // Since we verify the correct type cast at compile time on construction/assign we don't need to know the type info
    // here. Not needing the type info here enables us to use these operations in inline functions in header files when
    // the type pointed to by this class is only forward referenced.
    //注释， 操作符重载，TODO，没看懂。。。貌似在标准库里也没这个。。。求指教，用个新成语，不明觉厉 :)
    inline operator T * () const { return reinterpret_cast<T*>(_ptr); }
    //注释， 操作符重载, eg. (*p).doXX(); 注意对比下一个重载的操作符->
    inline T & operator * () const
    {
        CCASSERT(_ptr, "Attempt to dereference a null pointer!");
        return reinterpret_cast<T&>(*_ptr);
    }
    //注释， 操作符重载，使用智能指针这个栈变量就像用指针一样。eg. RefPtr p(new XXRef()); p->doXX()
    inline T * operator->() const
    {
        CCASSERT(_ptr, "Attempt to dereference a null pointer!");
        return reinterpret_cast<T*>(_ptr);
    }
    //注释， get
    inline T * get() const { return reinterpret_cast<T*>(_ptr); }
    
    //注释， 操作符重载，一堆堆的比较操作符，好理解。
    inline bool operator == (const RefPtr<T> & other) const { return _ptr == other._ptr; }
    
    inline bool operator == (const T * other) const { return _ptr == other; }
    
    inline bool operator == (typename std::remove_const<T>::type * other) const { return _ptr == other; }
    
    inline bool operator == (const std::nullptr_t other) const { return _ptr == other; }
    
    
    inline bool operator != (const RefPtr<T> & other) const { return _ptr != other._ptr; }
    
    inline bool operator != (const T * other) const { return _ptr != other; }
    
    inline bool operator != (typename std::remove_const<T>::type * other) const { return _ptr != other; }
    
    inline bool operator != (const std::nullptr_t other) const { return _ptr != other; }
    
    
    inline bool operator > (const RefPtr<T> & other) const { return _ptr > other._ptr; }
    
    inline bool operator > (const T * other) const { return _ptr > other; }
    
    inline bool operator > (typename std::remove_const<T>::type * other) const { return _ptr > other; }
    
    inline bool operator > (const std::nullptr_t other) const { return _ptr > other; }
    
    
    inline bool operator < (const RefPtr<T> & other) const { return _ptr < other._ptr; }
    
    inline bool operator < (const T * other) const { return _ptr < other; }
    
    inline bool operator < (typename std::remove_const<T>::type * other) const { return _ptr < other; }
    
    inline bool operator < (const std::nullptr_t other) const { return _ptr < other; }
    
        
    inline bool operator >= (const RefPtr<T> & other) const { return _ptr >= other._ptr; }
    
    inline bool operator >= (const T * other) const { return _ptr >= other; }
    
    inline bool operator >= (typename std::remove_const<T>::type * other) const { return _ptr >= other; }
    
    inline bool operator >= (const std::nullptr_t other) const { return _ptr >= other; }
    
        
    inline bool operator <= (const RefPtr<T> & other) const { return _ptr <= other._ptr; }
    
    inline bool operator <= (const T * other) const { return _ptr <= other; }
    
    inline bool operator <= (typename std::remove_const<T>::type * other) const { return _ptr <= other; }
    
    inline bool operator <= (const std::nullptr_t other) const { return _ptr <= other; }
    
    //注释， 操作符重载。使智能指针可用于bool表达式, eg: if(p && p->doxx()) {}.
    inline operator bool() const { return _ptr != nullptr; }
        
    inline void reset()
    {
    	//注释， 放弃对_ptr对持有。计数-1，并置空。
        CC_REF_PTR_SAFE_RELEASE_NULL(_ptr);
    }
        
    inline void swap(RefPtr<T> & other)
    {//注释， 交换。。
        if (&other != this)
        {
            Ref * tmp = _ptr;
            _ptr = other._ptr;
            other._ptr = tmp;
        }
    }
    
    //注释， 特殊情况的应用。注释已经很详细了。从引用计数角度看。
    /**
     * This function assigns to this RefPtr<T> but does not increase the reference count of the object pointed to.
     * Useful for assigning an object created through the 'new' operator to a RefPtr<T>. Basically used in scenarios
     * where the RefPtr<T> has the initial ownership of the object.
     *
     * E.G:
     *      RefPtr<cocos2d::Image> image;
     *      image.weakAssign(new cocos2d::Image());//new Image的时候，计数器已经是1了，且owner只有image。 故image这个智能指针不能在给他计数器+1.
     *
     * Instead of:
     *      RefPtr<cocos2d::Image> image;
     *      image = new cocos2d::Image();//new Image的时候计数器=1；赋给image时是通过重载的赋值运算符inline RefPtr<T> & operator = (T * other)，这里计数器又加1了。
     *                                   //计数器变为2，但owner只有1个，故需要release，让计数器2-1=1
     *      image->release();               // Required because new'd object already has a reference count of '1'.
     */
    inline void weakAssign(const RefPtr<T> & other)
    {
        CC_REF_PTR_SAFE_RELEASE(_ptr);
        _ptr = other._ptr;
    }
    
private:
    Ref * _ptr;
};
    
/**
 * Cast between RefPtr types statically.
 */
template<class T, class U> RefPtr<T> static_pointer_cast(const RefPtr<U> & r)
{
    return RefPtr<T>(static_cast<T*>(r.get()));
}

/**
 * Cast between RefPtr types dynamically.
 */
template<class T, class U> RefPtr<T> dynamic_pointer_cast(const RefPtr<U> & r)
{
    return RefPtr<T>(dynamic_cast<T*>(r.get()));
}

/**
 * Done with these macros.
 */
#undef CC_REF_PTR_SAFE_RETAIN
#undef CC_REF_PTR_SAFE_RELEASE
#undef CC_REF_PTR_SAFE_RELEASE_NULL

NS_CC_END

#endif  // __CC_REF_PTR_H__
```
* 简单归纳下代码
   1. 3个计数器相关的宏：+1；-1；-1并置空。
   1. 成员变量是Ref * _ptr;
   1. 一组构造函数，差异在参数(无参，空参，右值引用，左值引用， T*)
      1. RefPtr()
      1. RefPtr(std::nullptr_t ptr)
      1. RefPtr(RefPtr<T> && other)
      1. RefPtr(const RefPtr<T> & other)
      1. RefPtr(T * ptr)
   1. 一个析构函数
   1. 一组赋值运算符重载(空参，右值引用，左值引用， T*)
      1. RefPtr<T> & operator = (std::nullptr_t other)
      1. RefPtr<T> & operator = (RefPtr<T> && other)
      1. RefPtr<T> & operator = (const RefPtr<T> & other)
      1. RefPtr<T> & operator = (T * other)
   1. *重载, eg. (*p).doXX()
   1. ->重载,eg.   p->doXX()
   1. inline operator T * () const { return reinterpret_cast<T*>(_ptr); } TODO，不明觉厉
   1. 比较操作符重载==  !=  >  <  <=  >=
   1. 布尔操作符重载bool eg: if(p && p->doxx()) {}
   1. get， reset
   1. weakAssign， eg. RefPtr<cocos2d::Image> image;image.weakAssign(new cocos2d::Image()); 



### 如何用RefPtr
* TODO



# ref
* smart_ptr介绍 https://github.com/cheyiliu/All-in-One/wiki/smart_ptr
* C++之RAII惯用法 http://blog.csdn.net/hunter8777/article/details/6327704
* shared_ptr实现原理 http://blog.csdn.net/weiwenhp/article/details/8707969
* 编写移动构造函数 https://github.com/cheyiliu/All-in-One/wiki/C--11%E4%B8%AD%E7%9A%84%E5%8F%B3%E5%80%BC%E5%BC%95%E7%94%A8%26%26
* sample of shared_ptr https://github.com/cheyiliu/test4c/blob/master/ref_count/TestObjRef.cpp
* sample of shared_ptr https://github.com/cheyiliu/test4c/blob/master/smart_ptr/shared_ptr.cpp
* http://cn.cocos2d-x.org/tutorial/show?id=1668