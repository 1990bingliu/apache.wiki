### 常用命令
* 查看apahce工作模式 `$ apache2ctl -V`
```
$ apache2ctl -V | grep -i mpm
// 筛选 Server mpm
```

* 查看apahce加载的所有模块 `$ apache2ctl -M`

* 检查apache的conf文件配置是否有问题 `$ apache2ctl configtest`

### 使用`$ apache2ctl -t` 的坑
在配置`mod_fastcgi` 修改过conf后，用apache2ctl -t 测试，总是报错
```
AH00526: Syntax error on line 4 of /etc/apache2/mods-enabled/fastcgi.conf:
FastCgiIpcDir /var/lib/apache2/fastcgi: access for server (uid 1000, gid 1000) failed: write not allowed
Action '-t' failed.
The Apache error log may have more information.
```
这可是默认的配置，没改过，找了下uid=1000的用户，发现是自己当前的帐号。原来需要会用`sudo apache2ctl -t`