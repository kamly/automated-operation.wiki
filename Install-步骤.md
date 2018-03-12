## 步骤

注意：

如果之前已经使用`install.sh`安装过相关软件，需要使用`uninstall.sh`卸载相关软件，不然会有残留目录存在。因为在编写脚本的时候，并没有着重判断目录是否已经存在。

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



### mysql

1. 校验用户组和用户是否存在
2. 安装依赖
3. 下载软件包
4. 解压，移动目录，改名目录
5. 创建目录（data logs），设置权限
6. 更改命令的权限
7. 复制 服务脚本,赋值权限 和 修改 服务脚本 配置
8. 复制配置文件，初始化数据库
9. 设置 mysql 开机自启服务
10. 添加Mysql路径 
11. 开启mysql
12. 修改密码，运行远程连接
13. 添加动态链接库

>  source /etc/profile

>  \> 是定向输出到文件，如果文件不存在，就创建文件；如果文件存在，就将其清空. 

>  \>> 是将输出内容追加到目标文件中。如果文件不存在，就创建文件；如果文件存在，则将新的内容追加到那个文件的末尾，该文件中的原有内容不受影响。

## shi'yong

