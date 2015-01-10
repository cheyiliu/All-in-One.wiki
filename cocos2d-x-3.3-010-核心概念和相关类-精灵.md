# 精灵概述
* 终于迎来了cocos里面的第一个可见对象，精灵，小兴奋下(导演是幕后英雄；node是基类，是"void" object，主要定义公共属性和行为； scene是容器； layer是容器和负责事件监听)
* 精灵继承自Node，实现接口TextureProtocol
   *  TextureProtocol接口继承BlendProtocol接口;BlendProtocol定义了setBlendFunc,getBlendFunc;TextureProtocol定义了getTexture，setTexture
* 简单说精灵就是一个2d图片
* 精灵用的好坏会影响内存开销和性能，一般优化方法有：
   * 小图拼大图
   * 用同样的blending function
   * use sprite 'batch'
   

# 主要API
* create系列， create createWithXXX
* 来自基类接口的, setTexture setTexture setBlendFunc getBlendFunc
* 来自node的一些属性相关和addChild等
* batchNode相关，get set
* texutreRect相关, get set
* spritFrame相关， set get isDisplay
* TextureAtlas相关，get set
* flippedX, flippedY相关， set is
* other


