# 引子
* [[百度云推送]] 遇到了一个困惑，他里面用到了plugin的思路来部署jar
* 之前在网络上看到一些关于android插件开发的帖子，但自己没深入研究，借此机会深入理解下

# 网络上的例子-插件apk需要安装
* 使用“插件”模式定制皮肤1 http://www.longdw.com/plugin-skin/
* 使用“插件”模式定制皮肤2 http://www.longdw.com/plugin-skin-2/

## 思路
### 插件发现
* 
```       
        <activity
            android:name="com.xx.xxxxx.MainActivity"
            android:label="@string/app_name" >
            <intent-filter>
                <action android:name="com.xx.xx.plugin"/>
            </intent-filter>
        </activity>
```
* 
```       
        Intent intent = new Intent("com.xx.xx.plugin", null);
        pm = getPackageManager();
        pm.queryIntentActivities(intent, 0);
```
### 接口定义
### 加载使用插件


# 网络上的例子-插件apk'不'需要安装
* TODO

# 小结
