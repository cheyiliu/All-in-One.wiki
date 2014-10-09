# 明确下需求，crash log上报的范围
* app side
  * java, status: ok
  * native
    * throw exception to java, status: ok
    * panic directly in native, stauts: ok (这种情况的panic会在data/tombstones下有log(该目录要system权限drwx------ system   system            2014-09-23 19:26 tombstones)。这些log是由android/system/core/debuggerd/[tombstone.c](http://androidxref.com/4.4.4_r1/xref/system/core/debuggerd/tombstone.c)写入的；但tombstone.c的调用者是/system/core/debuggerd/[debuggerd.c](http://androidxref.com/4.4.4_r1/xref/system/core/debuggerd/debuggerd.c#319))
* system wide, status: ok(java + native)

# the key
* Thread.setDefaultUncaughtExceptionHandler
* [data/tombstones | debuggerd](http://androidxref.com/4.4.4_r1/xref/system/core/debuggerd/debuggerd.c#319)
* [data/system/dropbox | DropBoxManagerService](http://androidxref.com/4.4.4_r1/search?q=data%2Fsystem%2Fdropbox&defs=&refs=&path=&hist=&project=abi&project=art&project=bionic&project=bootable&project=build&project=cts&project=dalvik&project=developers&project=development&project=device&project=docs&project=external&project=frameworks&project=hardware&project=libcore&project=libnativehelper&project=ndk&project=packages&project=pdk&project=prebuilts&project=sdk&project=system&project=tools)
* [data/anr | dalvik.vm.stack-trace-file](http://androidxref.com/4.4.4_r1/search?q=dalvik.vm.stack-trace-file&defs=&refs=&path=&hist=&project=abi&project=art&project=bionic&project=bootable&project=build&project=cts&project=dalvik&project=developers&project=development&project=device&project=docs&project=external&project=frameworks&project=hardware&project=libcore&project=libnativehelper&project=ndk&project=packages&project=pdk&project=prebuilts&project=sdk&project=system&project=tools)
* TODO any other ways?

# android default behavior
* java side, in framework/base/core/java/com/android/internal/os/RuntimeInit.java, [see full source](http://androidxref.com/4.4.4_r1/xref/frameworks/base/core/java/com/android/internal/os/RuntimeInit.java)
```
   /**
     * Use this to log a message when a thread exits due to an uncaught
     * exception.  The framework catches these for the main threads, so
     * this should only matter for threads created by applications.
     */
    private static class UncaughtHandler implements Thread.UncaughtExceptionHandler {
        public void uncaughtException(Thread t, Throwable e) {
            try {
                // Don't re-enter -- avoid infinite loops if crash-reporting crashes.
                if (mCrashing) return;
                mCrashing = true;

                if (mApplicationObject == null) {
                    Slog.e(TAG, "*** FATAL EXCEPTION IN SYSTEM PROCESS: " + t.getName(), e);
                } else {
                    Slog.e(TAG, "FATAL EXCEPTION: " + t.getName(), e);
                }
Slog.e("test", "------------------------confirm---FATAL EXCEPTION: " + t.getName(), e);
                // Bring up crash dialog, wait for it to be dismissed
                ActivityManagerNative.getDefault().handleApplicationCrash(
                        mApplicationObject, new ApplicationErrorReport.CrashInfo(e));
            } catch (Throwable t2) {
                try {
                    Slog.e(TAG, "Error reporting crash", t2);
                } catch (Throwable t3) {
                    // Even Slog.e() fails!  Oh well.
                }
            } finally {
                // Try everything to make sure this process goes away.
                Process.killProcess(Process.myPid());
                System.exit(10);
            }
        }
    }

```
* native, debuggerd

# ref
* [ACRA](https://github.com/ACRA/acra) wrapped the Thread.setDefaultUncaughtExceptionHandler
* [Android-Error-Reporter
](https://github.com/tomquist/Android-Error-Reporter) wrapped the Thread.setDefaultUncaughtExceptionHandler
* http://stackoverflow.com/questions/601503/how-do-i-obtain-crash-data-from-my-android-application
* http://stackoverflow.com/questions/4434192/dropboxmanager-use-cases

# demo proj
* https://github.com/cheyiliu/test4android/tree/master/src/test/acra

# 扩展阅读
* How uncaught exceptions are handled
http://www.javamex.com/tutorials/exceptions/exceptions_uncaught_handler.shtml
```
The specific procedure is as follows. When an uncaught exception occurs, the JVM does the following:

    it calls a special private method, dispatchUncaughtException(), on the Thread class in which the exception occurs;
    it then terminates the thread in which the exception occurred1. 

The dispatchUncaughtException method, in turn, calls the thread's getUncaughtExceptionHandler() method to find out the appropriate uncaught exception handler to use. Normally, this will actually be the thread's parent ThreadGroup, whose handleException() method by default will print the stack trace. 
```
* [[android-debugd]]

# 其他线索
```
/data/local/tmp/*

/data/tmp/*

/data/system/usagestats/*

/data/system/appusagestates/*

/data/system/dropbox/*

/data/tombstones/*

/data/anr/*

logcat的日志在

/dev/log/main 
```
