# 明确下需求，crash log上报的范围
* app side
 * java
 * native
* system wide

# the key
* Thread.setDefaultUncaughtExceptionHandler
* TODO any other ways?

# open source
* [ACRA](https://github.com/ACRA/acra) wrapped the Thread.setDefaultUncaughtExceptionHandler

# demo proj
