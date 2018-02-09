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
3. 安装 jemalloc
4. 安装 openssl
5. 安装 pcre
6. 编译 nginx
7. 设置 nginx 配置   
8. 测试启动      


> ldconfig通常在系统启动时运行，而当用户安装了一个新的动态链接库时，就需要手工运行这个命令。
```
echo "/usr/local/lib" > /etc/ld.so.conf.d/usr_local_lib.conf # 将内容输出到/etc/ld.so.conf.d/usr_local_lib.conf
ldconfig
```
> /etc/init.d/nginx 服务脚本

> update-rc.d nginx defaults 服务器启动自启














