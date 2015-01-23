# proj.android分析

### AndroidManifest.xml
```
//1. use opengl es 2.0
<uses-feature android:glEsVersion="0x00020000" />

http://developer.android.com/guide/topics/manifest/uses-feature-element.html
android:glEsVersion
    The OpenGL ES version required by the application. The higher 16 bits represent the major number and the lower 16 bits represent the minor number. For example, to specify OpenGL ES version 2.0, you would set the value as "0x00020000", or to specify OpenGL ES 3.0, you would set the value as "0x00030000". 


//2. 问题1，在哪里用到的这个so?
        <!-- Tell Cocos2dxActivity the name of our .so -->
        <meta-data android:name="android.app.lib_name"
                   android:value="cpp_empty_test" />

//3. 支持的屏幕
 <supports-screens android:anyDensity="true"
                      android:smallScreens="true"
                      android:normalScreens="true"
                      android:largeScreens="true"
                      android:xlargeScreens="true"/>

http://developer.android.com/guide/topics/manifest/supports-screens-element.html
Lets you specify the screen sizes your application supports and enable screen compatibility mode for screens larger than what your application supports. It's important that you always use this element in your application to specify the screen sizes your application supports. 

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





