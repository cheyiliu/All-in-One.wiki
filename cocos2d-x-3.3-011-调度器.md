# 代码
* Scheduler类
* Timer TimerTargetSelector TimerTargetCallback的包装
* Node类针对Scheduler作了相关的包装函数

# API
* 开启schedule
* 取消unschedule
* 暂停pause
* 恢复resume
* 其他


# schedule参数类型
* ccSchedulerFunc：　CCScheduler.h:```typedef std::function<void(float)> ccSchedulerFunc;```
* SEL_SCHEDULE：　CCRef.h:```typedef void (Ref::*SEL_SCHEDULE)(float);```


# 本质
* Scheduler负责维护一堆类成员函数指针和对应的定时器属性，结合timer机制，实现定时callback
* 3.3中，Node这个基类的Scheduler成员是来自导演的，_scheduler = director->getScheduler(); 可以理解为是全局共享的。
* 导演的mainLoop每次循环都会调用Scheduler的update方法来触发相关update回调；或导演的mainLoop每次循环都会调用Scheduler的update方法，然后调用到timer的update并最终到trigger or cancel来触发相关回调。
* 定时事件分优先级，体现在Scheduler::update方法中的调用顺序。
* 基本数据结构
   * 针对update(每1帧调用1次)由3(_updatesNegList _updates0List _updatesPosList)个双向链表来维护(Scheduler::update调用时，遍历这三个链表来区分优先级)，同时提供了辅助_hashForUpdates来实现快速查找，删除等。相关构建函数(removeUpdateFromHash appendIn )
   * 针对非update的定时器由hash表维护，表头struct _hashSelectorEntry *_hashForTimers; hash表的每一项有一个ccArray timers，用来存放callback和timer相关属性。
   * 上面的hash结构由uthash实现。
   * 上面的双向链表结构由utlist实现。


# 扩展阅读
* uthash, https://github.com/troydhanson/uthash
* https://github.com/chukong/cocos-docs/blob/master/manual/framework/native/v3/scheduler/zh.md
* 推荐 http://www.cnblogs.com/mmidd/p/3768452.html
