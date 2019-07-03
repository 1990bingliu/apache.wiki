#### cgi、fastcgi 是什么

cgi与fastcgi是一种协议规范，其只fastcgi是cgi的等级版

#### cgi脚本是什么

cgi脚本是一类脚本的统称，比较php脚本实现了cgi规范，可叫php脚本为一种cgi脚本。

#### mod_php mod_fastcgi mod_fcgid 是什么

mod_php是apache2默认的php脚本解析模块，它是把php解析器作为apache2的一个模块，http请求到来apache时，apache直接处理php脚本；

mod_fastcgi及mod_fcgid，则是把php解析与apache2分离了。mod_fcgid是mod_fastcgi的升级
```
原 来的mod_fastcgi因为实现方式的限制，所以可能会创建了很多不必要的进程，而实际上只需要更少的进程就能处理同样的请求。 mod_fastcgi的另外一个问题是每一个CGI的多个进程都共享同一个管道文件，所有到同一个fastcgi的通讯都通过这个同名的管道文件进行， 这样当出现通讯错误的时候，根本不知道正在通讯的是哪一个fastcgi，于是也没有办法将这个有问题的进程杀死。

mod_fcgid尝 试使用共享内存来解决这个问题。共享内存里面有当前每个fastcgi进程的信息（包括进程号，进程使用的管道文件名等），当 每次尝试请求fastcgi工作的时候，Apache将会首先在共享内存里面查询，只有在共享内存里面发现确实没有足够的fastcgi进程了，才会创建 新的进程，这样可以保证当前创建的进程数量刚好能够处理客户的请求。另外，由于每一个fastcgi进程使用不同名称的管道文件，所以可以在通讯失败的时 候知道到底哪个fastcgi进程有问题，而能够尽早的将其剔除。

因为PHP现在还不能保证所有的扩展代码都是线程安全的，所以并不建议在Apache2的线程模式  下使用mod_php。而以FastCGI方式运行的PHP则是其中一个解决办法。另外，使用mod_fcgi还可以在不修改任何PHP代码的情况下，获 得数据库连接池的功能，大大减少PHP进程到数据库的连接。
```

php-cgi及php-fpm是一个实体程序，它们都实现了fastcgi规范。功能近似，但是php-fpm更好用。php-cgi是官方提供的，php-fpm是第三方开发的，但是现在已被php收编。

要使用php-cgi或php-fpm，apahce2需要安装mod_fastcgi或mod_fcgid，由于mod_fcgid更好用，所以理想的配合应使用，mod_fcgid+php-fpm来实现fastcgi