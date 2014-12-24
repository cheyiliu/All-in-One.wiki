# Node概述
* 继承自Ref
* 来自代码的详细说明
```
Node is the base element of the Scene Graph. Elements of the Scene Graph must be Node objects or subclasses of it.
 The most common Node objects are: Scene, Layer, Sprite, Menu, Label.

 The main features of a Node are:
 - They can contain other Node objects (`addChild`, `getChildByTag`, `removeChild`, etc)
 - They can schedule periodic callback (`schedule`, `unschedule`, etc)
 - They can execute actions (`runAction`, `stopAction`, etc)

 Subclassing a Node usually means (one/all) of:
 - overriding init to initialize resources and schedule callbacks
 - create callbacks to handle the advancement of time
 - overriding `draw` to render the node

 Properties of Node:
 - position (default: x=0, y=0)
 - scale (default: x=1, y=1)
 - rotation (in degrees, clockwise) (default: 0)
 - anchor point (default: x=0, y=0)
 - contentSize (default: width=0, height=0)
 - visible (default: true)

 Limitations:
 - A Node is a "void" object. If you want to draw something on the screen, you should use a Sprite instead. Or subclass Node and override `draw`.
```

# 主要API
### setter getter for Properties
* zOrder scale position skew rotation AnchorPoint ContentSize ...

### tag and name
* set get

### user data/object
* set get

### matrix
* get set

### shader
* get set

### parent操作
* set remove

### child操作
* add remove get sort

### 游戏生命周期
* isRunning onEnter onEnterTransitionDidFinish onExit onExitTransitionDidStart cleanup 

### 绘图
* draw visit

### actions相关
* runAction stopAction stopAllActions stopActionByTag getActionByTag

### 调度器相关
* setScheduler getScheduler scheduleUpdate scheduleUpdateWithPriority unscheduleUpdate schedule scheduleOnce unschedule unscheduleAllCallbacks update resume pause

### 坐标转换
* convertToNodeSpace convertToWorldSpace convertTouchToNodeSpace

### 物理引擎相关
* setPhysicsBody  getPhysicsBody removeFromPhysicsWorld


# 扩展阅读
* http://www.cnblogs.com/mmidd/p/3761290.html