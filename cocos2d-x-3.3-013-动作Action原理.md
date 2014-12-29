# 相关类
* Action及子类， 提供如何改变Node属性的算法
* Node，被Action改变的对象
* ActionManager，Action的驱动器



# Action类图
![coco 3.3 action class](https://github.com/cheyiliu/All-in-One/blob/master/res/cocos2d/cocos2d-x-3.3-action.jpg)



# 由一个例子说开
### 例子
```
// Move sprite 20 points to right in 2 seconds
auto moveBy = MoveBy::create(2, Vec2(20,0));
mySprite2->runAction(moveTo);
```
### 背后的故事
* MoveBy::create(2, Vec2(20,0));
```
//两段构造
MoveBy* MoveBy::create(float duration, const Vec2& deltaPosition)
{
    MoveBy *ret = new (std::nothrow) MoveBy();
    ret->initWithDuration(duration, deltaPosition);
    ret->autorelease();

    return ret;
}

bool MoveBy::initWithDuration(float duration, const Vec2& deltaPosition)
{
//调用父类函数将duration设置
    if (ActionInterval::initWithDuration(duration))
    {
//设置deltaPosition
        _positionDelta = deltaPosition;
        return true;
    }

    return false;
}
```

* mySprite2->runAction(moveTo);
```
Action * Node::runAction(Action* action)
{
    CCASSERT( action != nullptr, "Argument must be non-nil");
    _actionManager->addAction(action, this, !_running);
    return action;
}
```

* ActionManager::addAction
```
void ActionManager::addAction(Action *action, Node *target, bool paused)
{
    CCASSERT(action != nullptr, "");
    CCASSERT(target != nullptr, "");

    tHashElement *element = nullptr;
    // we should convert it to Ref*, because we save it as Ref*
    Ref *tmp = target;
//在hash表中查找target
//(这里的hash结构由uthash实现，在schedule 中也用过 https://github.com/cheyiliu/All-in-One/wiki/cocos2d-x-3.3-011-%E8%B0%83%E5%BA%A6%E5%99%A8 )
    HASH_FIND_PTR(_targets, &tmp, element);
    if (! element)//没找到
    {
        element = (tHashElement*)calloc(sizeof(*element), 1);
        element->paused = paused;
        target->retain();
        element->target = target;
        HASH_ADD_PTR(_targets, target, element);
    }

//确保element的actions数组有容量存储
     actionAllocWithHashElement(element);
 
     CCASSERT(! ccArrayContainsObject(element->actions, action), "");
//将action放入element->actions
     ccArrayAppendObject(element->actions, action);
 
//这一步很关键，建立Node和action的关系
     action->startWithTarget(target);
}
```



# 扩展阅读
* http://cn.cocos2d-x.org/tutorial/show?id=2035
* https://github.com/chukong/cocos-docs/blob/master/manual/framework/native/v3/action/zh.md
* http://blog.csdn.net/jackystudio/article/details/12770909
* http://blog.csdn.net/star530/article/details/20153367