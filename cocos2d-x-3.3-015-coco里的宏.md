# coco里的宏
* 太多了且定义的地方分散(或者说由于我是对代码不熟悉)， 故我在学习过程中逐步罗列下coco里经常用到的。 将本文当字典使吧。 查找时在浏览器ctl + f就好。


# 渔
* ```find . -name "*.h" |xargs  grep "CREATE_FUNC"```
* ```ack CREATE_FUNC```


# 鱼 (持续更新...)
* CL CLN在test-cpp里用的比较多
```
./cpp-tests/Classes/testBasic.h:#define CL(__className__) [](){ return __className__::create();}
./cpp-tests/Classes/testBasic.h:#define CLN(__className__) [](){ auto obj = new __className__(); obj->autorelease(); return obj; }
```

* CREATE_FUNC
```
./platform/CCPlatformMacros.h

/**
 * define a create function for a specific type, such as Layer
 * @param \__TYPE__  class type to add create(), such as Layer
 */
#define CREATE_FUNC(__TYPE__) \
static __TYPE__* create() \
{ \
    __TYPE__ *pRet = new __TYPE__(); \
    if (pRet && pRet->init()) \
    { \
        pRet->autorelease(); \
        return pRet; \
    } \
    else \
    { \
        delete pRet; \
        pRet = NULL; \
        return NULL; \
    } \
}

```