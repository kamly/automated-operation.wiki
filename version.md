# 版本

## v2.0

DO
- 整理目录
- 提供在线安装的选择
- 操作的命令行添加参数
- nginx http2
- 重写备份脚本
- 变量名字统一
- logstash filebeat的配置文件

TODO
- 脚本执行日志
- 其他系统校验

[版本链接](https://github.com/kamly/automated-operation/releases/tag/v2.0)

## v1.3
DO
- 更新 readme.md
- nginx 配置文件
- elkf 安装
- crontab 设置
- vim 插件安装

TODO
- 变量名字统一
- 目录重构
- supervisor 安装

[版本链接](https://github.com/kamly/automated-operation/releases/tag/v1.3)

## v1.2
DO
- 可以配置修改默认端口  mysql php-fpm nginx redis
- redis 设置密码
- 备份数据(redis mysql) 重置密码(redis mysql ) vhosts(增加，备份)

TODO
- 快速链接
- 变量名字统一
- nginx配置（配置ssh）

[版本链接](https://github.com/kamly/automated-operation/releases/tag/v1.2)

## v1.1
DO
- 卸载删除全部 ，不做mysql备份
- 创建目录，赋值对应的权限 
- 删除无关代码
- 日志位置
- 检测安装 `-d /usr/local/xx` （在mean.sh中仍有部分残留）
- 判断符号使用 ==
- 优化readme.md
- 增加注释

TODO
- 备份
- 修改密码
- 端口
- 变量形式

[版本链接](https://github.com/kamly/automated-operation/releases/tag/v1.1)

## v1.0

DO
- 能够在ubuntu下正常使用 `./install.sh` `./uninstall.sh`。

TODO
- 在未来的一段时间内，仅支持ubuntu。
- 接下来版本，需要继续优化 `./install.sh` `./uninstall.sh`。

[版本链接](https://github.com/kamly/automated-operation/releases/tag/v1.0)
