# 程序入口main
* 到目前为止，该仔细看看我们的main函数了


# proj.linux
```

int main(int argc, char **argv)
{
    // create the application instance
//
    AppDelegate app;
    return Application::getInstance()->run();
}
```