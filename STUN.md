### target
* 由这个引起[[android-crash-log-上报服务器]]，想实现后台可主动控制stb来，比如抓log

### open source 
* [STUNTMAN/c++](http://www.stunprotocol.org/)
   * compile
      1. sudo apt-get install libssl-dev
      1. sudo apt-get install libboost-dev
      1. make clean && make
   * uage
      1. ./stunserver
      1. ./stunclient stun.ekiga.net


* JSTUN: http://jstun.javawi.de/ 
* STUN: http://java.net/projects/stun 
* http://code.google.com/p/openwonderland-jvoicebridge/source/browse/branches/jp/stun/src/com/?r=345#com%2Fsun%2Fstun


### Binding Lifetime Discovery
* http://tools.ietf.org/html/rfc3489#section-10.2

### known stun servers in the wild
* stunserver.org (use to be very reliable, now appears down!)
* stun.ekiga.net
* stun.ideasip.com
* stun.softjoys.com
* stun.voipbuster.com
* stun.xten.com
* stun.sipgate.net (port 3478/3479 as well as 10000/10001)
* numb.viagenie.ca
* stun.ipshka.com

### res
* http://en.wikipedia.org/wiki/STUN
* http://www.jdrosen.net/uploads/1/5/0/0/15008848/stun_tutorial.pptx
* http://www.h3c.com.cn/MiniSite/Technology_Circle/Net_Reptile/The_Five/Home/Catalog/201206/747038_97665_0.htm
* http://www.h3c.com.cn/MiniSite/Technology_Circle/Net_Reptile/The_Five/