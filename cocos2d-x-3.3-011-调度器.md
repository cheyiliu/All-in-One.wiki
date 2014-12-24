# 代码
* 见Scheduler类
* Node类针对Scheduler作了相关的包装函数

# API
* 开启schedule
* 取消unschedule
* 暂停pause
* 恢复resume
* 其他


# schedule参数类型
* ccSchedulerFunc：　CCScheduler.h:typedef std::function<void(float)> ccSchedulerFunc;
* SEL_SCHEDULE：　CCRef.h:typedef void (Ref::*SEL_SCHEDULE)(float);


# 本质
* Scheduler负责维护一堆类成员函数指针和对应的定时器属性，结合timer机制，实现定时callback


# NOTE
* 3.3中，Node这个基类的Scheduler成员是来自导演的，_scheduler = director->getScheduler(); 可以理解为是全局共享的。
* 导演的mainLoop每次循环都会调用Scheduler的update方法来触发相关回调。


# 扩展阅读
* https://github.com/chukong/cocos-docs/blob/master/manual/framework/native/v3/scheduler/zh.md
* http://blog.csdn.net/jackystudio/article/details/12848473