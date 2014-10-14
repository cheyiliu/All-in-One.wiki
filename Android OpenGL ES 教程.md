### 笔记
* 图像构成：点 线 三角形。
* front face（前面），backface（背面），Backface Culling（隐面消除）。
* “复位开关”，glLoadIdentity() 它将清除虚拟世界中的一切旋转，移动或其他变化并将观察者置于原点。
* glClearColor(0.7, 0.7, 0.7, 1.0);清除颜色，RGBA颜色值，是0.0 到 1.0之间的浮点数。
* glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);清除颜色缓存（color buffer） 和 深度缓存（depth buffer）。
* glEnableClientState(GL_VERTEX_ARRAY);启动OpenGL的一项称为vertex arrays（顶点数组）的特性。
* glColor4f(1.0, 0.0, 0.0, 1.0);设置了绘图时所需的颜色。此行代码将绘图颜色设为鲜艳的红色。现在，直到下次调用 glColor4f()前所有的图形都是以红色绘制。
* glVertexPointer(3, GL_FLOAT, 0, &triangle);通知OpenGL顶点的数组在什么地方。
* glDrawArrays(GL_TRIANGLES, 0, 9);通知OpenGL通过刚才提交的顶点数组来绘制三角形。
* glDisableClientState(GL_VERTEX_ARRAY);禁止先前启动了的特性以保证不会被其他地方的代码弄混。

### ref
* [Android OpenGL ES 教程 - by 引路蜂](http://blog.csdn.net/column/details/apidemoopengl.html?&page=3)
  * [code of this guide](https://github.com/cheyiliu/test4opengles)
* [泰然教材](http://bbs.tairan.com/portal.php?mod=list&catid=3)
* [Apk bus 教材](http://www.apkbus.com/forum.php?mod=forumdisplay&fid=251&orderby=dateline&orderby=dateline&filter=author&t=3158628&page=3)