### 运行jar
* 命令：java -jar xx.jar
  * 异常：没有主清单属性
  * 原因：jar包中/META-INF/MANIFEST.MF文件少了Main-Class: your.package.mainClass
  * 解决办法：
      * /META-INF/MANIFEST.MF，添加Main-Class，并换行
      * 或通过eclipse - export - java Runnable Jar file - select the launch configuration - finish