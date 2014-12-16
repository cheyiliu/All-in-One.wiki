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
   1. 对象从别处获得(共享的对象): 先调用x->retain() ; 释放: x->release() [这时必须先retain了， 否则可能别的拥有者调用了release导致x对应的资源被真的释放， 这里获得的是一个野指针]


# 自动释放池
### 相关代码
* PoolManager
   * 单例模式
   * friend class AutoreleasePool;
   * 数据成员： std::vector<AutoreleasePool*> _releasePoolStack;
   * 公开接口： getInstance， destroyInstance， getCurrentPool， isObjectInPools
   * 私有函数(对friend class开放): push, pop
* AutoreleasePool
   * 数据成员： std::vector<Ref*> _managedObjectArray;
   * 公开接口： addObject， clear， contains
* Ref, Ref* Ref::autorelease(){ PoolManager::getInstance()->getCurrentPool()->addObject(this); return this; }
* DisplayLinkDirector, void DisplayLinkDirector::mainLoop(){ /*其余代码略*/ PoolManager::getInstance()->getCurrentPool()->clear(); }
* ApplicationProtocol, virtual ~ApplicationProtocol(){ PoolManager::destroyInstance(); }
* Node, 成员变量 Vector<Node*> _children;
* Vector, 成员变量std::vector<T> _data; 将引用技术功能和标准库里的vector包装。 ***注意*** AutoreleasePool PoolManager 的成员类型是标准库的类型。

### 加Log来分析相关流程
* TODO


# ref
* http://zh.wikipedia.org/wiki/%E5%BC%95%E7%94%A8%E8%AE%A1%E6%95%B0
* https://github.com/chukong/cocos-docs/blob/master/manual/framework/native/v2/memory/refcount-autoreleasepool/zh.md



# 附录, log for trace auto-release pool
```
--------- beginning of /dev/log/system

12-15 18:36:36.349 D/dalvikvm( 9071): Late-enabling CheckJNI
12-15 18:36:36.359 I/ActivityManager(  279): Start proc org.cocos2dx.cpp_empty_test for activity org.cocos2dx.cpp_empty_test/.AppActivity: pid=9071 uid=10157 gids={}
12-15 18:36:36.369 I/dalvikvm( 9071): Turning on JNI app bug workarounds for target SDK version 9...

12-15 18:36:36.579 D/dalvikvm( 9071): Trying to load lib /data/data/org.cocos2dx.cpp_empty_test/lib/libcpp_empty_test.so 0x40d55e90

12-15 18:36:36.619 D/dalvikvm( 9071): Added shared lib /data/data/org.cocos2dx.cpp_empty_test/lib/libcpp_empty_test.so 0x40d55e90
12-15 18:36:36.629 D/JniHelper( 9071): JniHelper::setJavaVM(0x2667f8), pthread_self() = 1074799912
12-15 18:36:36.649 D/main    ( 9071): cocos_android_app_init
12-15 18:36:36.669 D/dalvikvm(  347): GC_EXPLICIT freed 165K, 36% free 6443K/9955K, paused 2ms+3ms
12-15 18:36:36.699 D/Cocos2dxActivity( 9071): model=HTC T328w
12-15 18:36:36.709 D/Cocos2dxActivity( 9071): product=htc_primods
12-15 18:36:36.709 D/Cocos2dxActivity( 9071): isEmulator=false
12-15 18:36:36.759 D/memalloc(  347): /dev/pmem: Unmapping buffer base:0x548e5000 size:7557120 offset:6144000
12-15 18:36:36.829 D/libEGL  ( 9071): loaded /system/lib/egl/libGLES_android.so

12-15 18:36:36.849 D/libEGL  ( 9071): loaded /system/lib/egl/libEGL_adreno200.so

12-15 18:36:36.889 D/libEGL  ( 9071): loaded /system/lib/egl/libGLESv1_CM_adreno200.so
12-15 18:36:36.909 D/memalloc(  347): /dev/pmem: Unmapping buffer base:0x53b84000 size:14028800 offset:13905920
12-15 18:36:36.919 D/libEGL  ( 9071): loaded /system/lib/egl/libGLESv2_adreno200.so

12-15 18:36:36.969 I/Adreno200-EGLSUB( 9071): <ConfigWindowMatch:1991>: Format RGBA_8888.
12-15 18:36:36.979 D/cocos2d-x debug info( 9071): AutoreleasePool::AutoreleasePool(): 0x4434f0
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): PoolManager::push:        164, pool=0x4434f0 
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): {
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 	gl.supports_vertex_array_object: true
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 	gl.supports_BGRA8888: false
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 	gl.supports_ATITC: true
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 	gl.supports_S3TC: false
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 	cocos2d.x.version: cocos2d-x 3.3rc2
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 	gl.supports_discard_framebuffer: false
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 	cocos2d.x.compiled_with_profiler: false
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 	gl.supports_PVRTC: false
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 	cocos2d.x.build_type: DEBUG
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 	gl.renderer: Adreno (TM) 200
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 	gl.supports_ETC1: true
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 	cocos2d.x.compiled_with_gl_state_cache: true
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 	gl.version: OpenGL ES 2.0 2184622
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 	gl.supports_NPOT: true
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 	gl.max_texture_units: 20
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 	gl.vendor: Qualcomm
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 	gl.max_texture_size: 4096
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): }
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 
12-15 18:36:36.989 D/cocos2d-x debug info( 9071): 

12-15 18:36:37.740 D/cocos2d-x debug info( 9071): create rendererRecreatedListener for GLProgramState
12-15 18:36:37.760 D/cocos2d-x debug info( 9071): AppDelegate::applicationDidFinishLaunching():         28
12-15 18:36:37.810 D/cocos2d-x debug info( 9071): HelloWorld::scene():          9
12-15 18:36:37.810 D/cocos2d-x debug info( 9071): HelloWorld::init():         27
12-15 18:36:37.830 D/cocos2d-x debug info( 9071): cocos2d: fullPathForFilename: No file found at Arial. Possible missing file.
12-15 18:36:38.140 D/cocos2d-x debug info( 9071): HelloWorld::scene:         18 HelloWorld=0x9c5608
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop: 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop:       1300
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         67 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x443380 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x489228 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9c6fa8 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9824b8 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x982918 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x97bcb8 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x982a90 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x97bf90 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x982d88 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x983018 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9833e8 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9c2828 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x983878 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9c2c88 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9c3088 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x97f970 
12-15 18:36:38.180 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x97feb0 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9803a8 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x976100 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9763d8 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x976790 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x976c28 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9c4458 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9c49c8 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9c5060 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9c53f0 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9c4e10 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9c5ac8 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x977b50 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9c5878 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x978bc8 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9c5e78 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x979520 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9790c0 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x978e80 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9b58d0 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9b5c50 
12-15 18:36:38.190 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         73, obj=0x9c5608 
12-15 18:36:38.190 I/Adreno200-EGLSUB(  102): <CreateImage:813>: Android Image
12-15 18:36:38.190 I/Adreno200-EGLSUB(  102): <GetImageAttributes:1022>: RGBA_8888
12-15 18:36:38.210 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop: 
12-15 18:36:38.210 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop:       1300
12-15 18:36:38.220 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         67 
12-15 18:36:38.230 I/Adreno200-EGLSUB(  102): <CreateImage:813>: Android Image
12-15 18:36:38.230 I/Adreno200-EGLSUB(  102): <GetImageAttributes:1022>: RGBA_8888
12-15 18:36:38.230 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop: 
12-15 18:36:38.230 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop:       1300
12-15 18:36:38.240 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         67 
12-15 18:36:38.240 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop: 
12-15 18:36:38.240 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop:       1300
12-15 18:36:38.240 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         67 
12-15 18:36:38.250 I/Adreno200-EGLSUB(  102): <CreateImage:813>: Android Image
12-15 18:36:38.250 I/Adreno200-EGLSUB(  102): <GetImageAttributes:1022>: RGBA_8888
12-15 18:36:38.261 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop: 
12-15 18:36:38.261 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop:       1300
12-15 18:36:38.261 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         67 
12-15 18:36:38.261 W/CpuWake (  279): >>releaseCpuPerfWakeLock
12-15 18:36:38.261 W/CpuWake (  279): <<releaseCpuPerfWakeLock
12-15 18:36:38.271 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop: 
12-15 18:36:38.271 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop:       1300
12-15 18:36:38.281 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         67 
12-15 18:36:38.291 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop: 
12-15 18:36:38.291 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop:       1300
12-15 18:36:38.301 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         67 

# mainLoop 循环 删除掉很多这种log
12-15 18:36:38.271 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop: 
12-15 18:36:38.271 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop:       1300
12-15 18:36:38.281 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         67 
12-15 18:36:38.291 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop: 
12-15 18:36:38.291 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop:       1300
12-15 18:36:38.301 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         67 


12-15 18:36:40.052 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop:       1300
12-15 18:36:40.052 D/cocos2d-x debug info( 9071):  AutoreleasePool::clear:         67 
12-15 18:36:40.052 D/cocos2d-x debug info( 9071): HelloWorld::menuCloseCallback():         84
12-15 18:36:40.052 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::end:        927
12-15 18:36:40.052 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop: 
12-15 18:36:40.062 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::mainLoop:       1294
12-15 18:36:40.062 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::purgeDirector:        933
12-15 18:36:40.062 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::purgeDirector, before _scenesStack.clear();:        955
12-15 18:36:40.062 D/cocos2d-x debug info( 9071): HelloWorld::~HelloWorld:         22 HelloWorld=0x9c5608
12-15 18:36:40.062 D/cocos2d-x debug info( 9071):  DisplayLinkDirector::purgeDirector, after  _scenesStack.clear();:        957
12-15 18:36:40.072 D/Process ( 9071): killProcess, pid=9071
12-15 18:36:40.072 D/Process ( 9071): dalvik.system.VMStack.getThreadStackTrace(Native Method)
12-15 18:36:40.082 D/Process ( 9071): java.lang.Thread.getStackTrace(Thread.java:599)
12-15 18:36:40.082 D/Process ( 9071): android.os.Process.killProcess(Process.java:807)
12-15 18:36:40.082 D/Process ( 9071): org.cocos2dx.lib.Cocos2dxHelper.terminateProcess(Cocos2dxHelper.java:298)
12-15 18:36:40.082 D/Process ( 9071): org.cocos2dx.lib.Cocos2dxRenderer.nativeRender(Native Method)
12-15 18:36:40.082 D/Process ( 9071): org.cocos2dx.lib.Cocos2dxRenderer.onDrawFrame(Cocos2dxRenderer.java:91)
12-15 18:36:40.082 D/Process ( 9071): android.opengl.GLSurfaceView$GLThread.guardedRun(GLSurfaceView.java:1470)
12-15 18:36:40.082 D/Process ( 9071): android.opengl.GLSurfaceView$GLThread.run(GLSurfaceView.java:1224)
12-15 18:36:40.082 I/Process ( 9071): Sending signal. PID: 9071 SIG: 9
12-15 18:36:40.092 I/WindowManager(  279): WIN DEATH: Window{41491010 org.cocos2dx.cpp_empty_test/org.cocos2dx.cpp_empty_test.AppActivity paused=false}
12-15 18:36:40.092 W/WindowManager(  279): Force-removing child win Window{414be738 SurfaceView paused=false} from container Window{41491010 org.cocos2dx.cpp_empty_test/org.cocos2dx.cpp_empty_test.AppActivity paused=false}
12-15 18:36:40.102 I/ActivityManager(  279): Process org.cocos2dx.cpp_empty_test (pid 9071) has died.
12-15 18:36:40.102 W/ActivityManager(  279): Force removing ActivityRecord{41521878 org.cocos2dx.cpp_empty_test/.AppActivity}: app died, no saved state
```