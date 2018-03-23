## 使用

卸载脚本

### 命令

```
cd install_uninstall/

./uninstall.sh <options...> <software>  
options:    
          -s           指定软件卸载
          -v           指定软件不卸载
          -all         全部卸载
          -meun        进入菜单
software:
        Nginx
        Php
        Redis
        Mysql
        Elasticsearch
        Kibana
        Filebeat
        Logstash 

例子:
./uninstall.sh -s Time Nginx
./uninstall.sh -v Time Nginx
./uninstall.sh -all
./uninstall.sh -menu
```

### 截图

最终效果
![](http://ww1.sinaimg.cn/large/8c2e9604gy1fpmzlhpz90j227s15wn83.jpg)

