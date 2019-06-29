### 常用命令
* 查看apahce工作模式 `$ apache2ctl -V`
```
$ apache2ctl -V | grep -i mpm
// 筛选 Server mpm
```

* 查看apahce加载的所有模块 `$ apache2ctl -M`

* 检查apache的conf文件配置是否有问题 `$ apache2ctl configtest`