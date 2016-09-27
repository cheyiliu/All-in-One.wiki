* 收录两篇不错的关于layer-list用法的文章， 且经验证可行
   * [layer-list多图层叠加效果实现圆角功能 sharp属性详解](http://blog.csdn.net/shineflowers/article/details/46328541)
   * [Android样式的开发:layer-list篇](http://keeganlee.me/post/android/20150909)


* 部分摘要
   *layer-list可以添加多个item子节点，每个item子节点对应一个drawable资源，按照item从上到下的顺序叠加在一起，再通过设置每个item的偏移量就可以看到阴影等效果了。layer-list的item可以通过下面四个属性设置偏移量：

android:top 顶部的偏移量
android:bottom 底部的偏移量
android:left 左边的偏移量
android:right 右边的偏移量 
   * 实现listView圆角，我们把它拆分为三个部分，第一个部分是最顶端的那一行（我这里称为顶部），第二部分是中间部分（中间部分不需要圆角效果），第三部分是底部。