# 如何查看当前apache的工作模式prefork worker还是event模式？
* 查看apache工作模式 `$ apachectl -V` (注:apachectl可理解为apache control，其实是一段bash脚本)
```
Server version: Apache/2.4.18 (Ubuntu)
Server built:   2018-06-07T19:43:03
Server's Module Magic Number: 20120211:52
Server loaded:  APR 1.5.2, APR-UTIL 1.5.4
Compiled using: APR 1.5.2, APR-UTIL 1.5.4
Architecture:   64-bit
Server MPM:     prefork
  threaded:     no
    forked:     yes (variable process count)
Server compiled with....
 -D APR_HAS_SENDFILE
...
```
**Server MPM** 即为当前apache的工作模式（MPM：Multi-Processing Module,多路处理模块）


# 如何查看或监测当前apache的工作压力（服务器的请求量）



# 如何测试服务器压力



