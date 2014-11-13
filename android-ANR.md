### some clue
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