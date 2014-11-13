### 问题
* 由于xx问题想改平台ANR的时间实验， 但在哪里改呢？ 于是吭哧吭哧走起。。。

### 先找google得到some clue
* appNotResponding
   ```
housy@housy-desktop:~/android-4.3.1-r2/frameworks/base$ ack appNotResponding
core/java/android/app/IActivityController.aidl
60:    int appNotResponding(String processName, int pid, String processStats);

cmds/am/src/com/android/commands/am/Am.java
961:        public int appNotResponding(String processName, int pid, String processStats)

services/java/com/android/server/am/ActivityRecord.java
888:            service.appNotResponding(anrApp, r, this, false, "keyDispatchingTimedOut");

services/java/com/android/server/am/ActivityManagerService.java
3251:    final void appNotResponding(ProcessRecord app, ActivityRecord activity,
3359:                int res = mController.appNotResponding(app.processName, app.pid, info.toString());
7388:            appNotResponding(proc, null, null, aboveSystem, "keyDispatchingTimedOut");

services/java/com/android/server/am/ActiveServices.java
1856:            mAm.appNotResponding(proc, null, null, false, anrMessage);

services/java/com/android/server/am/BroadcastQueue.java
161:            mService.appNotResponding(mApp, null, null, false, mAnnotation);

   ```

* http://stackoverflow.com/questions/17613709/application-not-responding-aosp   
   ```
// Default input dispatching timeout if there is no focused application or paused window
// from which to determine an appropriate dispatching timeout.
const nsecs_t DEFAULT_INPUT_DISPATCHING_TIMEOUT = 5000 * 1000000LL; // 5 sec
   ```

* http://blog.csdn.net/itachi85/article/details/6918761   
   ```
    // How long we wait until we timeout on key dispatching.
    static final int KEY_DISPATCHING_TIMEOUT = 5*1000;
   ```

* http://blog.csdn.net/ameyume/article/details/7038265
   ```
// How long we allow a receiver to run before giving up on it.  
static final int BROADCAST_TIMEOUT = 10*1000; 

// How long we wait until we timeout on key dispatching.  
static final int KEY_DISPATCHING_TIMEOUT = 5*1000; 
   ```

* ANR分析和实例  http://blog.csdn.net/duzc309/article/details/9363465

### 初步分析-1 (基于android-4.3.1-r2的代码)
1. appNotResponding of ActivityManagerService， 这个函数调用时代表ANR已经发生，这个函数主要作了：输出Log，dump trace，发消息给主线程弹ANR对话框。
1. appNotResponding的可见性是包级的，那谁调用的他？ 查找结果如下：
   * ActiveServices.java, serviceTimeout [包级可见]
   * BroadcastQueue.java, broadcastTimeoutLocked [包级可见]
   * ActivityManagerService.java, inputDispatchingTimedOut [public]
   * ActivityRecord.java, keyDispatchingTimedOut [public]


### 初步分析-2