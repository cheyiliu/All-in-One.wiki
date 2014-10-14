# 笔记
## 基础部分 1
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

* 正如 OpenGL ES 允许你将所有顶点置于一个数组中，它还允许你将每个顶点使用的颜色置于一个颜色数组（color array）中。 通过下面方法启动颜色数组：glEnableClientState(GL_COLOR_ARRAY);
* 记住：如果你按绘制的正确次序提供顶点，那么你应该使用glDrawArrays()，但是如果你提供一个数组然后用另一个以索引值区分顶点次序的数组的话，那么你应该使用glDrawElements()。

## 基础部分 2
* OpenGL视口（viewport）虚拟世界是没有边界的，但计算机不可能处理无限的空间，所以OpenGL需要我们定义一个可以被观察者看到的空间。
* OpenGL ES中具有的两种不同的视口类型：正交和透视。
  * 透视（perspective）。OpenGL可以设定的视口中的一种就是使用透视。当你这样设置视口时，物体会随着移远而越来越小，视线会在物体移离观察者时最终交汇。这是对真实视觉的模拟；人们就是以这种方式观察世界的。glFrustumf();glViewport();
![透视图例](http://www.imobilebbs.com/wordpress/wp-content/uploads/2011/07/20110702003.png)
  * 正交（orthogonal） 视口。这种类型的视口，视线永远不会交汇而且物体不会改变其大小。没有透视效果。对于CAD程序以及其他各种目的是十分方便的，但因为它不像人们眼睛观察的方式所以看上去是不真实的，通常也不是你所希望的。正交视口的优点是容易定义。因为线永不交汇，你只需定义一个像箱子一样的3D空间 glOrthof(); glViewport();
![正交图例](http://bbs.tairan.com/data/attachment/portal/201109/14/232949axqyczcioqoqnqlg.jpg)



# ref
* [Android OpenGL ES 教程 - by 引路蜂](http://blog.csdn.net/column/details/apidemoopengl.html?&page=3)
  * [code of this guide](https://github.com/cheyiliu/test4opengles)
* [泰然教材](http://bbs.tairan.com/portal.php?mod=list&catid=3)
* [Apk bus 教材](http://www.apkbus.com/forum.php?mod=forumdisplay&fid=251&orderby=dateline&orderby=dateline&filter=author&t=3158628&page=3)