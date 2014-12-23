# layer概述
* 继承自Node
* 成员有键盘、touch、加速仪的事件监听器，那肯定和这些事件的监听相关了

# 主要api
* "乱花渐欲迷人眼"阿，头文件里各种CC_DEPRECATED_ATTRIBUTE, final修饰， 忽略掉对应的方法就好
```
//touch
    virtual bool onTouchBegan(Touch *touch, Event *unused_event); 
    virtual void onTouchMoved(Touch *touch, Event *unused_event); 
    virtual void onTouchEnded(Touch *touch, Event *unused_event); 
    virtual void onTouchCancelled(Touch *touch, Event *unused_event);

    virtual void onTouchesBegan(const std::vector<Touch*>& touches, Event *unused_event);
    virtual void onTouchesMoved(const std::vector<Touch*>& touches, Event *unused_event);
    virtual void onTouchesEnded(const std::vector<Touch*>& touches, Event *unused_event);
    virtual void onTouchesCancelled(const std::vector<Touch*>&touches, Event *unused_event);

//acceleration
    virtual void onAcceleration(Acceleration* acc, Event* unused_event);

//key
    virtual void onKeyPressed(EventKeyboard::KeyCode keyCode, Event* event);
    virtual void onKeyReleased(EventKeyboard::KeyCode keyCode, Event* event);
```