# 《霍比特人3-五军之战》结尾是什么样子的？
1. 主角的图片播放fade in fade out动画
2. 在1过程中fade in时图片略有放大
3. 图片上面有文字(这里涉及到素材的准备，图片，文字等，这一点先忽略)
4. 在主角的图片用上述动画播放完成之后，显示一张静态图片，图片上有从下向上翻滚的文字
5. 非动画元素，背景音乐，《the last goodbye》



# 思路
* fade in fade out动画，cocos的cpp-tests里面演示的transitionCrossFade和这个效果比较相符
* 背景音乐播放不难，参考官方文档
* 上下翻滚的文字，暂无思路，TODO
* fade in时图片略有放大，应该简单的缩放API就能搞定



# 素材的准备
1. 截图， 用如下命令截图若干 ```ffmpeg -ss 02:13:58 -i "F:\迅雷下载\[阳光电影www.ygdy8.co
m].霍比特人3：五军之战.HD.576p.中英双字幕.rmvb"  -f image2 15.jpg```
2. 下载背景音乐《the last goodbye》
3. 下载背景音乐的歌词，用作最后从下往上滚动的文字



# 编码
* 完整工程见 https://github.com/cheyiliu/Cocos2d-x-scene-transition
* FadeIn FadeOut 的思路是利用场景切换的动画效果实现，FadeIn FadeOut部分的代码 https://github.com/cheyiliu/Cocos2d-x-scene-transition/releases/tag/tag_fadeIn_fadeOut_ready
   ```
void HelloWorld::doTrans(float dt){
	log("do trans from %d", sIndex);
	Director::getInstance()->replaceScene(
			TransitionCrossFade::create(1, HelloWorld::scene())
			);
}

scheduleOnce(schedule_selector(HelloWorld::doTrans), 5);
   ```
* TODO， FadeIn时缓慢放大
* TODO， 最后一张人物图片展示后，上下滚动的文字



# 扩展阅读
* 官方文档，音乐播放 http://cn.cocos2d-x.org/tutorial/show?id=2448