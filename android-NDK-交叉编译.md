#1.安装ndk stand alone 模式
~/android-ndk-r9$ ./build/tools/make-standalone-toolchain.sh --platform=android-14 --install-dir=/home/housy/桌面/ndk-cross/

#2.env
export  PATH=/home/housy/桌面/ndk-cross/bin/:$PATH

#3.configure
./configure CC=arm-linux-androideabi-gcc --host=arm-linux

#4.make
make

