```
#!/usr/local/bin/lua
--hello lua
print 'hello lua'


--[[
number test
--]]
print ("===----->number test");
num = 1024 print (num);
num = 3.0 print (num);
num = 3.1416 print (num);
num = 314.16e-2 print (num);
num = 0.31416E1 print (num);
num = 0xff print (num);
num = 0x56 print (num);


--char test
print ("===----->char test");
a = 'alo\n123"'
print (a);
a = "alo\n123\""
print (a);
a = '\97lo\10\04923"'
print (a);
a = [[alo
123"]]
print (a);


--loop
print ("===----->loop test");
print ("sum of 1 to 100");
sum = 0
num = 1
while num <= 100 do
    sum = sum + num
    num = num + 1
end
print("sum =",sum)

print ("sum of 1 to 100");
sum = 0
for i = 1, 100 do
    sum = sum + i
end
print("sum =",sum)

print ("sum of 1 to 100, jishu");
sum = 0
for i = 1, 100, 2 do
    sum = sum + i
end
print("sum =",sum)

print ("sum of 1 to 100, oushu");
sum = 0
for i = 100, 1, -2 do
    sum = sum + i
end
print("sum =",sum)


--if else
print ("===----->if else test");
age = 30
set = "Male"
if age == 40 and sex =="Male" then
    print("男人四十一枝花")
elseif age > 60 and sex ~="Female" then
    print("old man without country!")
elseif age < 20 then
    io.write("too young, too naive!\n")
else
    print("input your age:")
    local age = io.read()
    print("Your age is "..age)
end


--
```

### 参考
* http://coolshell.cn/articles/10739.html
* http://www.uml.org.cn/embeded/201505053.asp