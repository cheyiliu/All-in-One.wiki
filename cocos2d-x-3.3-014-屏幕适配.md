# 引子
* 我在跑cpp-empty-test例子的时候注意到一点： 图片上标的分辨率的字眼为何没显示完整？ 于是深入挖掘了下， 先从官网找了两篇不错的文章， 然后自己修改cpp-empty-test里相关代码测试。 特记录下心得。



# 适配要解决的问题
* 问题本质是一套基于某特定分辨率设计如何在众多不同分辨率设备上的显示问题。是个宽高的缩放问题。
   1. 要不要保持宽高比例进行缩放？保持：不保持
   2. 缩放的比例是多少合适？



# Cocos2d给我们提供的方案
### 几个概念
* 设计分辨率，可以天马行空，要多大有多大
* 资源分辨率(游戏背景资源分辨率)，理想情况是和设计分辨率一样，这样省得各种计算。但既然是资源，用它就有开销，所以实际情况和设计分辨率会有差异。
* 屏幕分辨率，即各种设备的真实分辨率。我们的目的是要自动适配，那在使用过程中是不需要考虑实际的分辨率的。

### 几处代码
1. 定义设计分辨率```static cocos2d::Size designResolutionSize = cocos2d::Size(宽度, 高度);```
2. 资源分辨率到设计分辨率的映射比例```director->setContentScaleFactor()```
3. 设计分辨率到屏幕分辨率的映射策略(是否保持款高比+缩放比例)ResolutionPolicy

### 适配过程
1. 资源分辨率到设计分辨率的映射```director->setContentScaleFactor(比例)， 比例一般取值MAX(largeResource.size.height/designResolutionSize.height, largeResource.size.width/designResolutionSize.width) 或者MIN(largeResource.size.height/designResolutionSize.height, largeResource.size.width/designResolutionSize.width)```
2. 设计分辨率到屏幕分辨率的映射```glview->setDesignResolutionSize(designResolutionSize.width, designResolutionSize.height, ResolutionPolicy::SHOW_ALL);```



# 实践
### 理解ResolutionPolicy
* 前提： 设计分辨率和资源分辨率成正比
   ```
//定义设计分辨率，和资源分辨率相等. static Resource largeResource  =  { cocos2d::Size(2048, 1536), "ipadhd" };
1. designResolutionSize = cocos2d::Size(2048, 1536);

//设置资源分辨率到设计分辨率的映射比例
2. 
            searchPath.push_back(largeResource.directory);
            director->setContentScaleFactor(MAX(largeResource.size.height/designResolutionSize.height, largeResource.size.width/designResolutionSize.width));
            FileUtils::getInstance()->setSearchPaths(searchPath);

//设计分辨率到屏幕分辨率的映射策略
3. glview->setDesignResolutionSize(designResolutionSize.width, designResolutionSize.height, ResolutionPolicy::SHOW_ALL);
   ```
* 调整代码3中ResolutionPolicy的取值，得如下结论
   * ResolutionPolicy::SHOW_ALL， 保持宽高比例，图片完整显示，但某个方向两侧可能有黑边
   * ResolutionPolicy::NO_BORDER，保持宽高比例，图片可能不完整显示，某个方向能完整显示，另外一个方向显示部分
   * ResolutionPolicy::FIXED_WIDTH，保持宽高比例，宽度方向填满，长度方向可能拉长或压缩
   * ResolutionPolicy::FIXED_HEIGHT，保持宽高比例，长度方向填满，宽度方向可能拉长或压缩
   * ResolutionPolicy::EXACT_FIT，不保持宽高比例，就是SHOW_ALL有黑边的方向被拉伸


### 理解setContentScaleFactor
* 保持前面实验的代码不变，```director->setContentScaleFactor(MAX(largeResource.size.height/designResolutionSize.height, largeResource.size.width/designResolutionSize.width));```中的参数值=1
* 给setContentScaleFactor传2.0， 显示效果，图片宽高变为原来的1/2了
* 给setContentScaleFactor传0.5， 显示效果，图片宽高变为原来的2倍了，画面仅显示了1/2的宽高
* 给setContentScaleFactor传4.0， 显示效果，图片宽高变为原来的1/4了
* 更改设计分辨率=(2048/2, 1536)，ResolutionPolicy::EXACT_FIT， 给setContentScaleFactor传```MAX(largeResource.size.height/designResolutionSize.height, largeResource.size.width/designResolutionSize.width)```(MAX=2)，ResolutionPolicy::SHOW_ALL，时宽度方向填满，高度占屏幕高度1/2
* 更改设计分辨率=(2048/2, 1536)，ResolutionPolicy::EXACT_FIT， 给setContentScaleFactor传```MIN(largeResource.size.height/designResolutionSize.height, largeResource.size.width/designResolutionSize.width)```(MIN=1)，ResolutionPolicy::SHOW_ALL，时高度方向填满，宽度度是屏幕宽度2背，(仅显示了中间的1/2)
 



# 扩展阅读
* http://cn.cocos2d-x.org/tutorial/show?id=1366
* http://cn.cocos2d-x.org/article/index?type=cocos2d-x&url=/doc/cocos-docs-master/manual/framework/native/v3/multi-resolution/zh.md