# 《霍比特人3-五军之战》结尾是什么样子的？
1. 主角的图片播放fade in fade out动画
2. 在1过程中fade in时图片略有放大
3. 图片上面有文字，文字无动画(这里涉及到素材的准备，图片，文字等，这一点先忽略)
4. 非动画元素，背景音乐，《the last goodbye》



# 思路
* fade in fade out动画，cocos的cpp-tests里面演示的transitionCrossFade和这个效果比较相符
* 背景音乐播放不难，参考官方文档
* fade in时图片略有放大，应该简单的缩放API就能搞定



# 素材的准备
1. 截图， 用如下命令截图若干 ```ffmpeg -ss 02:13:58 -i "F:\迅雷下载\[阳光电影www.ygdy8.co
m].霍比特人3：五军之战.HD.576p.中英双字幕.rmvb"  -f image2 15.jpg```
2. 下载背景音乐《the last goodbye》



# 编码
* 完整工程见 https://github.com/cheyiliu/Cocos2d-x-scene-transition
* FadeIn FadeOut 的思路是利用场景切换的动画效果实现，
   ```
void HelloWorld::doTrans(float dt){
	log("do trans from %d", sIndex);
	Director::getInstance()->replaceScene(
			TransitionCrossFade::create(1, HelloWorld::scene())
			);
}

scheduleOnce(schedule_selector(HelloWorld::doTrans), 5);
   ```
* FadeIn时缓慢放大， 播放了一个放大的Action， 这里有个细节， 配合TransitionCrossFade的切换时间，这个动画需要做点延时才不会卡顿
   ```
	    auto actionSeq = Sequence::create(
	    		DelayTime::create(1),
				ScaleTo::create(4, 1.08f),
	            nullptr);
	    sprite->runAction(actionSeq);
   ```



# 效果图
* linux下截图命令： ```byzanz-record -d 4 -x 10 -y 150 -w 810 -h 460 huobite3.gif```，这次的截图有点大，大家预览时耐心等待下。若大家有更好的截图工具，多谢推荐。
![用cocos仿霍比特人3片尾动画](https://github.com/cheyiliu/All-in-One/blob/master/res/cocos2d/cocos%E4%BB%BF%E9%9C%8D%E6%AF%94%E7%89%B9%E4%BA%BA3%E7%89%87%E5%B0%BE.gif)



# 扩展阅读
* 官方文档，音乐播放 http://cn.cocos2d-x.org/tutorial/show?id=2448
* 课后题， 霍比特人最后一张人物图片展示后，上下滚动的字幕如何用cocos实现？