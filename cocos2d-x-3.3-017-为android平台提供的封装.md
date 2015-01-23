# proj.android分析

### AndroidManifest.xml
```
//1. use opengl es 2.0
<uses-feature android:glEsVersion="0x00020000" />

http://developer.android.com/guide/topics/manifest/uses-feature-element.html
android:glEsVersion
    The OpenGL ES version required by the application. 
The higher 16 bits represent the major number and the lower 16 bits 
represent the minor number. For example, to specify OpenGL ES 
version 2.0, you would set the value as "0x00020000",
 or to specify OpenGL ES 3.0, you would set the value as "0x00030000". 


//2. 问题1，在哪里用到的这个so?
        <!-- Tell Cocos2dxActivity the name of our .so -->
        <meta-data android:name="android.app.lib_name"
                   android:value="cpp_empty_test" />

//3. 支持的屏幕尺寸
 <supports-screens android:anyDensity="true"
                      android:smallScreens="true"
                      android:normalScreens="true"
                      android:largeScreens="true"
                      android:xlargeScreens="true"/>

http://developer.android.com/guide/topics/manifest/supports-screens-element.html
Lets you specify the screen sizes your application supports 
and enable screen compatibility mode for screens larger than 
what your application supports. It's important that you always
use this element in your application to specify the screen sizes 
your application supports. 

```


### assets目录
* 从Resources拷贝的资源


### jni目录
* 出了make file外， 有个main.cpp， 内容如下
```
//log相关
#define  LOG_TAG    "main"
#define  LOGD(...)  __android_log_print(ANDROID_LOG_DEBUG,LOG_TAG,__VA_ARGS__)

using namespace cocos2d;

//看起来怪怪的，new了一个AppDelegate之后，就不管了
//对比linux平台的，至少还调用了run方法
//问题2，谁调用的这个方法？
void cocos_android_app_init (JNIEnv* env, jobject thiz) {
    LOGD("cocos_android_app_init");
    AppDelegate *pAppDelegate = new AppDelegate();
}

```


### libs目录
* 由于我编译了，这个目录下有对应ABI的so


### src目录
* AppActivity 代码如下
```
//看样子，料全在基类了
public class AppActivity extends Cocos2dxActivity {
}
```

### 小结下proj.android
* 留了两个问题待解答，别的没啥




# cocos针对android平台的封装
### cocos/platform/android/目录下都有什么
* ControllerManualAdapter //粗略过了下代码，和游戏手柄相关，略
* java代码
```
//android加速度传感器事件对接。注册监听器后，android产生相应事件并
//回调到Cocos2dxAccelerometer的onSensorChanged再经过
//Cocos2dxGLSurfaceView.queueAccelerometer(x,y,z,sensorEvent.timestamp);
//之后调用到Cocos2dxAccelerometer的本地方法onSensorChanged
//该方法所在位置Java_org_cocos2dx_lib_Cocos2dxAccelerometer.cpp，
//该方法在native层dispatchEvent一个传感器事件
Cocos2dxAccelerometer.java

//java层的图片工具类，简单跟了下代码，调用方向是从native方法调用到java层
Cocos2dxBitmap.java

//自定义了一个编辑对话框，对输入类型，键盘显示隐藏等做了些包装
Cocos2dxEditBoxDialog.java

//自定义编辑框，特殊处理了back按键
Cocos2dxEditText.java

//自定义handler，主要和弹出对话框相关
Cocos2dxHandler.java

//工具类，UserDefault存储相关的jni调用，获取包名，终止进程等
//主要调用方向是native到java
Cocos2dxHelper.java

//数据库存储，主要供native端调用到java
Cocos2dxLocalStorage.java

//lua相关
Cocos2dxLuaJavaBridge.java

//java层的音乐播放相关，包装的MediaPlayer，用来播放长的音乐等
//主要由Cocos2dxHandler.java调用过来
//看样子音乐播放这块多半就是用的java层的播放器了
Cocos2dxMusic.java

//java层的音乐播放相关，包装的用soundpool，
//用来播一些短的反应速度要求高的音效
Cocos2dxSound.java

//输入事件监听相关，配合Cocos2dxGLSurfaceView的工作
Cocos2dxTextInputWraper.java

//Typeface cache相关
Cocos2dxTypefaces.java

//android视频播放器，MediaPlayer+SurfaceView
//对应的helper用来将videoview从父控件动态添加删除，简化调用等
Cocos2dxVideoView.java
Cocos2dxVideoHelper.java

//自定义webview，类似上面的视频播放器的封装
Cocos2dxWebView.java
Cocos2dxWebViewHelper.java

//游戏手柄相关
GameControllerAdapter.java
GameControllerDelegate.java
GameControllerUtils.java


//代码多放在后面单独看TODO
Cocos2dxActivity.java
//代码多放在后面单独看TODO
Cocos2dxRenderer.java
//代码多放在后面单独看TODO
Cocos2dxGLSurfaceView.java
```

* cpp
```
CCApplication-android.cpp
CCApplication-android.h
CCCommon-android.cpp
CCDevice-android.cpp
CCFileUtils-android.cpp
CCFileUtils-android.h
CCGL-android.h
CCGLViewImpl-android.cpp
CCGLViewImpl-android.h
CCPlatformDefine-android.h
CCStdC-android.h
javaactivity-android.cpp
DPIJni.cpp
DPIJni.h
IMEJni.cpp
IMEJni.h
Java_org_cocos2dx_lib_Cocos2dxAccelerometer.cpp
Java_org_cocos2dx_lib_Cocos2dxBitmap.cpp
Java_org_cocos2dx_lib_Cocos2dxBitmap.h
Java_org_cocos2dx_lib_Cocos2dxHelper.cpp
Java_org_cocos2dx_lib_Cocos2dxHelper.h
Java_org_cocos2dx_lib_Cocos2dxRenderer.cpp
JniHelper.cpp
JniHelper.h
TouchesJni.cpp
```





