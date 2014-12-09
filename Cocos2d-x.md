# 官网
* http://cn.cocos2d-x.org/
* https://github.com/cocos2d/cocos2d-x

# run cpp-tests
* pc:      xp + vs2010 + cocos2d-x-2.2.5
* android: ubuntu10.04 + android(adt-bundle-linux-x86_64-20140702 /home/housy/android-ndk-r10c) + cocos2d-x-3.3rc2 
   * sudo apt-get install ant1.8
   * cd cocos2d-x/build
   * python ./android-build.py cpp-empty-test -p 20
   * python ./android-build.py cpp-tests -p 20