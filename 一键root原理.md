# 获得root权限的方法
* 修改rom的方法，直接把su命令和su命令管理器程序给刷到rom里；
* 一种和修改rom类似，先刷recovery，再用recovery安装升级包，这个升级包里，包含了su命令和su命令管理器程序。这种方法唯一的坏处是会破坏原始recovery，有些机器会有记录，导致不能保修（虽然还是有方法清除这个纪录，但麻烦）；
* 最后一种很牛x，就是live root，360一键root就是一个典型例子。连上usb线，windows机器里的360一键root运行一会，就通过usb把su和root权限管理器给安装到/system/{bin,app}下了。这是何等的简单粗暴。一个普通应用程序做到了只有root权限才能做到的事情。
   * live root,其原理是利用系统的漏洞提权，在*inux系统里，有了root权限，就可以对整个系统为所欲为了。 普通程序想获得root权限，不是那么容易的，需要漏洞。

# 原理
* TODO

# 相关工具
* 360一键root
* z4root

# ref
* http://bbs.360safe.com/forum.php?mod=viewthread&tid=41587&extra=page%3D2
* http://bbs.360safe.com/thread-41617-1-1.html
* http://www.360rootw.com/root/yuanli/
* http://www.xyliu.info/2013/08/360-live-root/