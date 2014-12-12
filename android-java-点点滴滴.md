# java

# android
* framework/base/preloaded-classes 该文件包含若干预加载的class。 曾经改过一个bug， ANR相关的， 一个控件类初始化时有大量浮点运算， 导致偶尔发生ANR， 研究后将该类放到预加载类中， 问题得以解决。
* ~/android-4.3.1-r2/build$ source envsetup.sh 加载envsetup后， 有几个小工具值得用用: croot, 在android任意source目录直接退到android代码根目录； cgrep, grep for c c++ 和头文件； jgrep, 搜*.java； resgrep, 搜资源。 还有其他相关的，具体可查看envsetup.sh源码。
