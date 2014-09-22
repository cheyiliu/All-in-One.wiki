# dex2jar, apktool 和 jdgui 最新版本下载，分别见google code官方
* https://code.google.com/p/android-apktool/downloads/list
* http://code.google.com/p/dex2jar/downloads/list
* http://code.google.com/p/innlab/downloads/list

# 获取源码步骤
* 首先将apk文件后缀改为zip并解压，得到其中的classes.dex, 运行
```
dex2jar.bat    classes.dex
```
* 用jdgui打开生成的jar包查看即可
* 或者用jdgui命令'save all sources'另存源代码，解压导入eclipse查看。

# 获取资源步骤
运行 `apktool.bat  d  -f   xxx.apk   xxx_res`

### ref
﻿http://blog.csdn.net/sunboy_2050/article/details/6727581