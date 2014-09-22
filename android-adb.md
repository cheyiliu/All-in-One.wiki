#adb logcat
## 过滤tag test
`adb logcat -s test`

等价于

`adb logcat -s test:V`

等价于

`adb logcat *:S test:V`

等价于

`adb logcat *:S test`

## 过滤tag test 并查找关键字
`adb logcat -s test | grep grep -E "EXCEPTION|keyword2|keyword3"`
(这里仅能显示含有关键字的每一行)

## 过滤tag test 并查找关键字， 且显示关键字行的前后几行
`adb logcat -s test | grep -i "EXCEPTION" -B 5 -A 15`


#命令行启动activity and service
adb shell am startservice --user 0 com.ccdt.clingupnp.dmr/com.ccdt.clingupnp.dmr.service.dlnashare.UPnPService

adb shell am start --user 0 com.ccdt.clingupnp.dmr/com.ccdt.clingupnp.dmr.service.dlnashare.UPnPActivity

adb shell am start --user 0 com.pplive.androidtv/com.pplive.androidtv.FirstActivity

adb shell am start -n com.pplive.androidtv/com.pplive.androidtv.FirstActivity

# Save log to file
see https://github.com/cheyiliu/Catlog