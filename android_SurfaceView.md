### 问题
* 在一个页面， 上面部分有个类似进度加载的动画效果，下面部分是一些textView的展示等。 然后在更新下面部分的textView的时候居然会导致上面的imageView的旋转动画(帧动画)……
* 在尝试了viewLayerType和精简view层级结构无解后，用surface自己来画旋转动画，问题解决。

### 参考
* http://blog.csdn.net/yanzi1225627/article/details/8581200
* http://blog.csdn.net/yanzi1225627/article/details/8236309
* http://blog.csdn.net/luoshengyang/article/details/8661317/