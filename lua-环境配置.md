```
curl -R -O http://www.lua.org/ftp/lua-5.3.1.tar.gz
tar zxf lua-5.3.1.tar.gz
cd lua-5.3.1
make linux test
make linux install

遇到错误，“lua.c:80:31: fatal error: readline/readline.h: 没有那个文件或目录”
解决：在ubuntu下要安装 apt-get install libreadline-dev
```

* hello lua
```
执行Lua命令，
输入 print "hello lua"
```


