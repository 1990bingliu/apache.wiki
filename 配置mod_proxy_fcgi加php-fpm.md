### 如何选择apache2 实现fastcgi方式呢
`引言`

查了很多资料，理解了mod_php、mod_factcgi、mod_fcgid，并一一测试，最后以为mod_fcig+php-fpm应该是apache2下的最先进的方案。后来看了以下文，方知不全面啊。[原文](http://blog.path8.net/archives/6578.html)


在apache下整合fastCGI模式运行的php-fpm，似乎网上很少相关材料，就连英文版材料也少。只要是php-fpm，基本上都是与nginx搭配。查了一大批相关资料，写本文总结一下。

apache下有多个fastCGI的支持方案：至少有mod_fcgi、mod_fastcgi、mod_proxy_fcgi等。这两个模块都有点老，尤其mod_fastcgi自从2007年以来就没有更新，略掉不谈，事实上没用过用。mod_proxy_fcgi模块是httpd 2.4+的版本正式引入，通过简洁的一行 ProxyPassMatch 指令即可。


### 看干货