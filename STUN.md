### open source 
* [STUNTMAN/c++](http://www.stunprotocol.org/)
   * compile
      1. sudo apt-get install libssl-dev
      1. sudo apt-get install libboost-dev
      1. make clean && make
   * uage
      1. ./stunserver
      1. ./stunclient stun.ekiga.net

* [PJSIP/c](http://www.pjsip.org/)
   * [PJNATH - Open Source ICE, STUN, and TURN Library](http://www.pjsip.org/pjnath/docs/html/)
      * compile
        1. download souce from http://www.pjsip.org/
        1. ./configure
        1. make dep && make clean && make
      * usage
        1. ./pjturn-srv-x86_64-unknown-linux-gnu
        1. ./pjturn-client-x86_64-unknown-linux-gnu 192.168.6.72:3478 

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
* http://www.h3c.com.cn/MiniSite/Technology_Circle/Net_Reptile/The_Five/Home/Catalog/201206/747037_97665_0.htm
* http://www.h3c.com.cn/MiniSite/Technology_Circle/Net_Reptile/The_Five/