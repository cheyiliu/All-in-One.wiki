用ubuntu10.04好久了，有些开源项目在它上跑不起来，说python版本太老。但ubuntu官网没python的更新。
好吧自己从网上找了一篇帖子 http://www.cnblogs.com/KiloNet/archive/2013/06/20/3145786.html
开始了我的手动更新。
帖子说的没错，我更新的过程中出现插曲了。。。

机缘巧合，我执行sudo rm -rf python后没执行sudo ln -s /usr/local/Python-3.3.2/bin/python3 ./python
机器重启后，中文输入法调不出来了，sudo时提示找不到python了。。。

恢复办法，bios有密码先放电，用ubuntu的引导盘(刚好我有)，进入引导系统，sudo ln -s /usr/bin/python2.6 ./python
重启进入原来的系统，提示sudo没了。。。先从别的地方找到对应版本的sudo。再次引导进入引导系统。拷贝sudo，设置权限
chmod u+s sudo；chmod a+x sudo；

重启恢复正常。。。