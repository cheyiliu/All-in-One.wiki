### android permission
* 权限模型
   * 在用户端看到的权限是： permission+签名
   * 在linux端看到的权限是： uid+gid
* permission+签名如何被映射成uid+gid的？
   * TODO
* 例子：同一个apk(申请一个system级别的read logs权限)， cat /proc/28218/status的差异在groups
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



### ref
* http://blog.csdn.net/a332324956/article/details/17439047
* http://blog.csdn.net/a332324956/article/details/17452749
* http://blog.csdn.net/a332324956/article/details/17881841
* http://blog.csdn.net/zdwzzu2006/article/details/7747977