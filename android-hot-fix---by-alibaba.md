# Android在线热更新hot fix - AndFix试用
* 开源库地址https://github.com/alibaba/AndFix

### 原理
* ![principle.png](https://github.com/alibaba/AndFix/blob/master/images/principle.png)
* ![bug fix process](https://github.com/alibaba/AndFix/raw/master/images/process.png)

### run demo
* 具体步骤参考开源库地址
* 注意，执行```apkpatch.bat -f 3.apk -t 1.apk -o output -k xx.keystore -p xxx-a yy -e xxx```生成的是一个目录，我们用到的是目录里面的xxx.apatch，将这个apatch推到手机即可
* 测试工程，主要用于代码学习，在native和java层加了log，地址https://github.com/cheyiliu/test4XXX/tree/master/test4AndFix-master

### 其他
* 测试1，新增方法和修改方法均可hot fix
* 测试2，新增类并调用，不可行，app异常退出
* 测试3，在测试1的基础上，删除掉patch后重启app或者重启手机再起app，fix依然有效，框架留有缓存(/data/data/com.euler.andfix/files)
