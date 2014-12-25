# 相关类
* 什么是事件？ Event及子类EventXXX，核心成员_type
* 谁监听事件？ EventListener及子类EventListenerXXX，核心成员_onEvent
* 谁派发事件？ EventDispatcher分发器，核心方法dispatchEvent
* 谁产生事件？ 对接的各平台和coco框架以及自定义。在目录cocos2d-x-3.3/cocos/下， 执行命令ack dispatchEvent便知



# 类图-够扁平
![coco 3.3 event](https://github.com/cheyiliu/All-in-One/blob/master/res/cocos2d-x-3.3-event.jpg)



# 工作流
```
    _mouseListener = EventListenerMouse::create();
// 注释：在create的调用中， 会调到基类init方法， 在init方法中
// 会给基类核心成员_onEvent赋值，并将_onEvent和成员
// onMouseMove onMouseUp onMouseDown onMouseScroll
// 之间建立调用关系。
// 相当于提供一层抽象， EventDispatcher只关系EventType，然后根据EventType
// 回调_onEvent， 事件的进一步划分就在_onEvent作处理了。

//回调赋值
    _mouseListener->onMouseMove = [=](Event *event){...};
    _mouseListener->onMouseUp = [=](Event *event){...};
    _mouseListener->onMouseDown = [=](Event *event){...};
    _mouseListener->onMouseScroll = [=](Event *event){...};

//加入监听
    _eventDispatcher->addEventListenerWithSceneGraphPriority(_mouseListener, this);




//接下来就等事件的发生并派发
    Director::getInstance()->getEventDispatcher()->dispatchEvent(&event);
//注释：在这里最终回调到listener->_onEvent(event);
```

* 回调过程概括为：
```
Director::getInstance()->getEventDispatcher()->dispatchEvent(&event);
listener->_onEvent(event);
_onEvent里面在调用更细分的事件函数，eg. onMouseMove
```
有一处例外就是， EventListenerTouch的_onEvent在init的时候传入的是nullptr， 故在dispatchEvent的时候， 有个专门的函数dispatchTouchEvent用来处理touch事件的回调。




# NOTE
* 导演类全局实例化了一个EventDispatcher



# TODO
* EventDispatcher里的派发管理逻辑



# 扩展阅读
* https://github.com/chukong/cocos-docs/blob/master/manual/framework/native/v3/event-dispatcher/zh.md
* http://www.cnblogs.com/mmidd/p/3782484.html
* 观察者模式 https://github.com/cheyiliu/test4java/blob/master/src/test/design/pattern/behavior/testObserver.java