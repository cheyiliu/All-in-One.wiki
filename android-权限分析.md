# android permission
## 权限模型
* 在用户端看到的权限是： permission+签名
* 在linux端看到的权限是： uid+gid

## permission+签名如何被映射成uid+gid的？
### 常量定义
* http://androidxref.com/4.4.4_r1/xref/system/core/include/private/android_filesystem_config.h  在java解析platform.xml时通过jni调用涉及到
   * This is the master Users and Groups config for the platform. DO NOT EVER RENUMBER.
   * eg. 
   ```
   #define AID_LOG           1007  /* log devices */
   static const struct android_id_info android_ids[] = {
   // some other
   { "log",           AID_LOG, },
   // some other
   ```
* http://androidxref.com/4.4.4_r1/xref/frameworks/base/data/etc/platform.xml  这个文件将会被拷贝到android系统的/etc/permissions目录下，供映射时解析
   * The following tags are associating low-level group IDs with   
permission names.  By specifying such a mapping, you are saying   
that any application process granted the given permission will   
also be running with the given group ID attached to its process,   
so it can perform any filesystem (read, write, execute) operations   
allowed for that group.    
(译： 如果apk申请READ_LOGS权限，则会在安装apk时，给此进程增加一个组，组名为log，使用的接口为setgid())
   * eg. 
   ```
    <permission name="android.permission.READ_LOGS" >
        <group gid="log" />
    </permission>
   ```
* http://androidxref.com/4.4.4_r1/xref/frameworks/base/core/res/AndroidManifest.xml，该文件负责系统所有权限的定义
* /data/system/packages.xml, created by http://androidxref.com/4.4.4_r1/xref/frameworks/base/services/java/com/android/server/pm/Settings.java#205

### 映射
* see this for more info http://blog.csdn.net/yangwen123/article/details/9464779
* TODO

## 例子
* 同一个apk(申请一个system级别的read logs权限)分别安装到/data/app和/system/app/下， cat /proc/pid/status的差异在groups
  ```
/system/app, 
u0_a49    28218 1159  483984 23932 ffffffff 40046ee4 S com.ccdt.crashreport
root@android:/ # cat /proc/28218/status
Name:	cdt.crashreport
State:	S (sleeping)
Tgid:	28218
Pid:	28218
PPid:	1159
TracerPid:	0
Uid:	10049	10049	10049	10049
Gid:	10049	10049	10049	10049
FDSize:	256
Groups:	1007 1028 3003 50049 


/data/app, 
u0_a49    5850  1159  482936 24156 ffffffff 40046ee4 S com.ccdt.crashreport
root@android:/ # cat /proc/5850/status
Name:	cdt.crashreport
State:	S (sleeping)
Tgid:	5850
Pid:	5850
PPid:	1159
TracerPid:	0
Uid:	10049	10049	10049	10049
Gid:	10049	10049	10049	10049
FDSize:	256
Groups:	1028 3003 50049 
  ```


# system app vs 3rd part app
* The only thing special about a system application beyond this is that there are a handful of signature permissions that can also be granted to any app on the system image. 



# ref
* android权限代码分析1 http://blog.csdn.net/a332324956/article/details/17439047
* android权限代码分析2 http://blog.csdn.net/a332324956/article/details/17452749
* android权限代码分析3 http://blog.csdn.net/a332324956/article/details/17881841
* Linux下/proc目录简介 http://blog.csdn.net/zdwzzu2006/article/details/7747977
* /proc/pid/status解释 http://blog.chinaunix.net/uid-24347760-id-2943156.html
* http://stackoverflow.com/questions/4264981/android-system-app-101