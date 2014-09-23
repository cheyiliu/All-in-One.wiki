# 明确下需求，crash log上报的范围
* app side
 * java, status: ok
 * native, status: throw exception to java, ok; panic directly in native, NOT ok;
* system wide, status: TODO

# the key
* Thread.setDefaultUncaughtExceptionHandler
* TODO any other ways?

# open source
* [ACRA](https://github.com/ACRA/acra) wrapped the Thread.setDefaultUncaughtExceptionHandler
* [Android-Error-Reporter
](https://github.com/tomquist/Android-Error-Reporter) wrapped the Thread.setDefaultUncaughtExceptionHandler

# demo proj
