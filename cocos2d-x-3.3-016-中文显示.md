# 引子
* (在ubuntu14.04，跑的pc版本的demo) 我在创建label时， 直接将中文传入， 好吧， 显示乱码了。 
* 在android上， 同样的创建方式， 显示正常。(有点凌乱)



# 方式1-读plist文件
* plist简单示例, string_zh.plist
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>username</key>
    <string>中国 北京 hello world</string>
</dict>
</plist>
```
* 代码
```
    CCDictionary *strings = CCDictionary::createWithContentsOfFile("string_zh.plist");
    String* pStr = static_cast<String*>(strings->objectForKey("username"));
    auto label = LabelTTF::create(pStr->getCString(), "Arial", TITLE_FONT_SIZE);
```


# 方式2
* TODO



# 参考阅读
* plist http://zengrong.net/post/1981.htm
* http://cn.cocos2d-x.org/tutorial/show?id=1912