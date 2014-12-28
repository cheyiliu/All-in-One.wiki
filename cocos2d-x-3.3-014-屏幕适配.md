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
3. 设计分辨率到屏幕分辨率的映射策略(是否保持款高比+缩放比例)
   * ResolutionPolicy::SHOW_ALL， 保持宽高比例，图片完整显示，但某个方向两侧有黑边
   * ResolutionPolicy::NO_BORDER，保持宽高比例，图片可能不完整显示，宽度方向显示完整，高度方向上下有截取
   * ResolutionPolicy::FIXED_WIDTH，保持宽高比例，图片不完整显示，宽度方向显示完整，高度方向上下有截取
   * ResolutionPolicy::FIXED_HEIGHT，保持宽高比例，图片完整显示，宽度方向显示完整且有黑边，高度方向完整显示
   * ResolutionPolicy::EXACT_FIT，不保持宽高比例，图片完整显示，宽度方向有拉伸，高度方向完整显示


# 实践出真知
### 先易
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

### 后难

# 理解ResolutionPolicy
* 实践出真知，我们来调整cpp-empty-test的代码，下面的部分代码差异来自git diff显示。
```
1.修改设计分辨率， AppMacros.h
-static cocos2d::Size designResolutionSize = cocos2d::Size(480, 320);
+static cocos2d::Size designResolutionSize = cocos2d::Size(2048, 1536);//改成资源中最高分辨率的

2.修改资源选择路径，AppDelegate.cpp
//直接注释掉原来的逻辑
+//    // if the frame's height is larger than the height of medium resource size, select large resource.
+//     if (frameSize.height > mediumResource.size.height)
+//     {
+//        searchPath.push_back(largeResource.directory);
+//
+//        director->setContentScaleFactor(MAX(largeResource.size.height/designResolutionSize.height, largeResource.size.width/designResolutionSize.width
+//     }
+//    // if the frame's height is larger than the height of small resource size, select medium resource.
+//    else if (frameSize.height > smallResource.size.height)
+//    {
+//        searchPath.push_back(mediumResource.directory);
+//
+//        director->setContentScaleFactor(MAX(mediumResource.size.height/designResolutionSize.height, mediumResource.size.width/designResolutionSize.wid
+//    }
+//    // if the frame's height is smaller than the height of medium resource size, select small resource.
+//     else
+//    {
+//        searchPath.push_back(smallResource.directory);
+//
+//        director->setContentScaleFactor(MAX(smallResource.size.height/designResolutionSize.height, smallResource.size.width/designResolutionSize.width
+//    }

//强行选择最高分辨率的资源，这样的话，我们的设计分辨率和资源分辨率就是一样的了。
    	{
            searchPath.push_back(largeResource.directory);

            director->setContentScaleFactor(MAX(largeResource.size.height/designResolutionSize.height, largeResource.size.width/designResolutionSize.width));
    	}

3. 必要的log
	log(" TITLE_FONT_SIZE=%f)", TITLE_FONT_SIZE);
	log(" frameSize(w=%f, h=%f)", frameSize.width, frameSize.height);
	log(" designResolutionSize(w=%f, h=%f)", designResolutionSize.width, designResolutionSize.height);
	log(" MAX=%f)", MAX(largeResource.size.height/designResolutionSize.height, largeResource.size.width/designResolutionSize.width));
	log(" MIN=%f)", MIN(largeResource.size.height/designResolutionSize.height, largeResource.size.width/designResolutionSize.width));


4. 依次调整ResolutionPolicy的取值并观察记录
glview->setDesignResolutionSize(designResolutionSize.width, designResolutionSize.height, ResolutionPolicy::XXX);

```

* 我们的几个分辨率： 
```
以像素为单位：   设计分辨率=资源分辨率=2048x1536 屏幕分辨率=960x640
以高度为基本单位：设计分辨率=资源分辨率=1.333x1） 屏幕分辨率1.5x1
以宽度为基本单位：设计分辨率=资源分辨率=1x0.75） 屏幕分辨率1x0.667

```

* ResolutionPolicy取值的结果
   * ResolutionPolicy::SHOW_ALL， 保持宽高比例，图片完整显示，但横向两侧有黑边
   * ResolutionPolicy::NO_BORDER，保持宽高比例，图片不完整显示，宽度方向显示完整，高度方向上下有截取
   * ResolutionPolicy::FIXED_WIDTH，保持宽高比例，图片不完整显示，宽度方向显示完整，高度方向上下有截取
   * ResolutionPolicy::FIXED_HEIGHT，保持宽高比例，图片完整显示，宽度方向显示完整且有黑边，高度方向完整显示
   * ResolutionPolicy::EXACT_FIT，不保持宽高比例，图片完整显示，宽度方向有拉伸，高度方向完整显示



# 理解setContentScaleFactor
* 在前面代码的基础上继续实验
* 式样0，代码不变，setContentScaleFactor的参数值= MAX(largeResource.size.height/designResolutionSize.height, largeResource.size.width/designResolutionSize.width) = 1
* 实验1，修改```static cocos2d::Size designResolutionSize = cocos2d::Size(2048*2, 1536*2);```，setContentScaleFactor的参数值=0.5，显示没变化
* 实验2，还原实验1的代码，修改setContentScaleFactor(2)，显示的背景图片长宽变为原来的1/2
* 实验2，还原实验2的代码，修改setContentScaleFactor(0.5)，显示的背景图片长宽变为原来的2倍
   


# 相关api
* TODO

# 扩展阅读
* http://cn.cocos2d-x.org/tutorial/show?id=1366
* http://cn.cocos2d-x.org/article/index?type=cocos2d-x&url=/doc/cocos-docs-master/manual/framework/native/v3/multi-resolution/zh.md