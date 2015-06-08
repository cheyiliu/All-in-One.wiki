* 下载并解压
* path导出，在.bashrc中增加`export NDK_ROOT=/home/dd/bin/android-ndk-r10e
export PATH=$NDK_ROOT:$PATH`
* 测试 ` dd@ubuntu:~/bin/android-ndk-r10e/samples/hello-jni/jni$ ndk-build -C . `
* 注意： android.mk要放到jni目录下才行