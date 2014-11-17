### concepts
* DMR
* DMC
* DMS

### open source
* cling java
   * cling 1.0.4版本对机顶盒有线网络支持不够，fixed in ccdt cling
   * cling 2.0.1依赖jetty的几个jar包，但在eclipse环境下，总是运行时报错 ``` java.lang.NoClassDefFoundError: org.eclipse.jetty.server.Server ``` , fixed， 大部分jar包来自2.0.1cling自带demo里面的apk(解压后目录unpacked-embedded-jars + 自己下载jetty版本中的jetty-server-8.1.8.v20121106.jar)   

      ```
javax.servlet-3.0.0.v201112011016.jar
jetty-client-8.1.8.v20121106.jar
jetty-http-8.1.8.v20121106.jar
jetty-io-8.1.8.v20121106.jar
jetty-security-8.1.8.v20121106.jar
jetty-server-8.1.8.v20121106.jar
jetty-servlet-8.1.8.v20121106.jar
jetty-util-8.1.8.v20121106.jar
      ```   

* platinum c++

### demo
* TODO