# run testCpp
* pc: xp + vs2010 + ***cocos2d-x-2.2.5***
   * 由于我pc上按的是vs2010，所以我跑的2.2.5，过程很顺利。

* pc: ubuntu10.04 + gcc4.8 + ***cocos2d-x-3.3rc2***
   * 先遇到[[unrecognized command line option “-std=c++11”]]
   * 后make的时候错误“cocos2d-x-3.3rc2/cocos/platform/desktop/CCGLViewImpl-desktop.cpp:287: undefined reference to `glfwSetErrorCallback'”
   * 先暂停linux下的编译了
   * ***后记***
      1. 更新ubuntu到14.04，方法见[[windows下制作ubuntu的u盘启动盘]]
      1. 运行命令，在安装deps的时候多试了好多次才成功的
         ```
$ cd cocos2d-x/build
$ ./install-deps-linux.sh
$ cmake ..
$ make
         ```
 
* android: ubuntu10.04 + android(adt-bundle-linux-x86_64-20140702 + android-ndk-r10c) + ***cocos2d-x-3.3rc2***
   * 在android上跑testCpp要安装ant1.8，别的没什么了，过程很顺利。最后是apk下载地址。
   * sudo apt-get install ant1.8
   * cd cocos2d-x/build
   * python ./android-build.py cpp-empty-test -p 20
   * python ./android-build.py cpp-tests -p 20
   * ***CppTests-debug.apk下载*** http://pan.baidu.com/s/1bncYtRL