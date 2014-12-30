# coco里的宏
* 太多了且定义的地方分散(或者说由于我是对代码不熟悉)， 故我在学习过程中逐步罗列下coco里经常用到的。 将本文当字典使吧。 查找时在浏览器ctl + f就好。

# 持续更新
* CL CLN在test-cpp里用的比较多
```
./cpp-tests/Classes/testBasic.h:#define CL(__className__) [](){ return __className__::create();}
./cpp-tests/Classes/testBasic.h:#define CLN(__className__) [](){ auto obj = new __className__(); obj->autorelease(); return obj; }
```