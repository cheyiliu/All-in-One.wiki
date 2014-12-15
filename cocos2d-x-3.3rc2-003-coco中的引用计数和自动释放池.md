# 引用计数
### 3.3rc2里面关于引用技术相关核心类是Ref， 下面是简化后的class Ref
   ```
class CC_DLL Ref
{
public:
    /**
     * Retains the ownership.
     *
     * This increases the Ref's reference count.
     */
    void retain();

    /**
     * Releases the ownership immediately.
     *
     * This decrements the Ref's reference count.
     *
     * If the reference count reaches 0 after the descrement, this Ref is
     * destructed.
     */
    void release();

    /**
     * Releases the ownership sometime soon automatically.
     *
     * This descrements the Ref's reference count at the end of current
     * autorelease pool block.
     *
     * If the reference count reaches 0 after the descrement, this Ref is
     * destructed.
     *
     * @returns The Ref itself.
     */
    Ref* autorelease();

    /**
     * Returns the Ref's current reference count.
     *
     * @returns The Ref's reference count.
     */
    unsigned int getReferenceCount() const;

protected:
    /**
     * Constructor
     *
     * The Ref's reference count is 1 after construction.
     */
    Ref();

public:
    /**
     * deConstructor
     */
    virtual ~Ref();

protected:
    /// count of references
    unsigned int _referenceCount;

};




Ref::Ref()
: _referenceCount(1) // when the Ref is created, the reference count of it is 1
{
}

Ref::~Ref()
{
}

void Ref::retain()
{
    CCASSERT(_referenceCount > 0, "reference count should greater than 0");
    ++_referenceCount;
}

void Ref::release()
{
    CCASSERT(_referenceCount > 0, "reference count should greater than 0");
    --_referenceCount;

    if (_referenceCount == 0)
    {
        delete this;
    }
}

Ref* Ref::autorelease()
{
    PoolManager::getInstance()->getCurrentPool()->addObject(this);
    return this;
}

unsigned int Ref::getReferenceCount() const
{
    return _referenceCount;
}
   ```
### Ref代码分析
* 在该类构造的时候_referenceCount = 1
* retain, ++_referenceCount;
* release, --_referenceCount;    if (_referenceCount == 0) { delete this; }
* autorelease和下面的自动释放池一起讲解


### 原理分析及Ref的用法
* c++标准做法是new delete配对，保证堆上对象的释放， 也即谁拥有谁负责。 但当一个堆上的对象被多个其他对象共享时， 谁来最终释放这个共享对象是个麻烦事情， 怎么办呢， 引用计数就是解决方案之一， 它用retain release代替了new delete。 当对象被共享者持有时， 共享者调用对应的retain使计数+1， 共享者用完该共享对象后调用release使计数-1。 这样当最后一个共享者用完并调用release之后， 共享对象的_referenceCount == 0， 共享对象delete自己， 资源正确释放。 引用计数可以免除跟踪对象所有权的担子，因为当使用引用计数后，对象自己拥有自己。当没人再使用它时，它自己自动销毁自己。
* 故我们该怎样用retain release呢
   1. new分配: x = new xxxRef; 释放: x->release() [这时候可以用c++的标准做法delete x(但前提是知道x没被共享)，不推荐]
   1. 对象从别处获得(共享的对象): 先调用x->retain() ; 释放: x->release() [这时候只能用这种方式安全释放了]


# 自动释放池



# ref
* https://github.com/chukong/cocos-docs/blob/master/manual/framework/native/v2/memory/refcount-autoreleasepool/zh.md