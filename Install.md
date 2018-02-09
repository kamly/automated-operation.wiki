## 安装

### 时间同步

1. 安装ntpdate
2. 同步asia命令
3. 将系统时钟同步到硬件时钟
4. 设置软连

> 软链接就是：“ln –s 源文件 目标文件”


### nginx

1. 安装必要依赖
2. 安装 zlib
3. 安装 jemalloc,将/usr/local/lib 加入默认的系统联接库
4. 安装 openssl
5. 安装 pcre
6. 校验用户组和用户是否存在
7. 编译 nginx
8. 设置 nginx 配置   
9. 测试启动      


> ldconfig通常在系统启动时运行，而当用户安装了一个新的动态链接库时，就需要手工运行这个命令。

> /etc/init.d/nginx 服务脚本

> update-rc.d nginx defaults 服务器启动自启


### php

1. 校验用户组和用户是否存在
2. 安装 curl
3. 安装依赖
4. 安装 libmcrypt
5. 将 /usr/local/lib 加入默认的系统联接库
6. 安装 php

[判断用户和用户组](http://blog.csdn.net/bluishglc/article/details/42060223)
[/etc/passwd的内容](http://blog.csdn.net/yangbodong22011/article/details/50753906)


### redis

1. 解压，复制目录，
2. 设置软连
3. 复制脚本文件
4. 设置 redis 开机自启
5. 复制配置文件
6. 修改配置文件
7. 脚本内容，开启服务

> systemctl daemon-reload  刷新 脚本内容



















