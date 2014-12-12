# 工程结构
```
cpp-empty-test
	Classes  // 公共代码， 或平台无关代码
	proj.android // proj.xxx 是支持的各平台入口代码
	proj.ios
	proj.linux
	proj.mac
	proj.win8.1-universal
	proj.win32
	proj-wp8-xaml
	Resources  // 资源
	CMakeLists.txt // cmake配置文件
```


# 类
* class  AppDelegate : private cocos2d::Application
   * 负责app启动后游戏场景的加载
   * 负责app前后切换的相关业务逻辑， 如停止后台音乐

* class HelloWorld : public cocos2d::Layer
   * 游戏场景的某层-layer，包括一个label, sprite和menu
   * 这个类中用到了一个宏， CREATE_FUNC(HelloWorld);
      ```
定义在cocos2d-x-3.3rc2/cocos/platform/CCPlatformMacros.h 看了定义就很明白了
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

* AppMacros.h
   * 相关宏定义

# 流程

# 小结