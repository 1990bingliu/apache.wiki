### 采用ubuntu16.04+apache2.4+mod_fastcgi模块 运行php， 按如下配置，结果html可正常访问，php文件则直接显示原代码，或显示空白
问题现象如下：
```
1. `info.php`文件在`/var/www/tp5/public/`目录下，访问`info.php`时，显示空白
2. `phpmyadmin`是个软链接，在`/var/www/tp5/public/`目录下，访问时，直接显示主页的原代码
3. `test.html`是个静态文件，访问时，可正常访问
```

* apache2开启了`mod_fastcgi`、`actions`模块，关闭了`php_mod`模块

- 模块的全局配置如下 `/etc/apache2/mod-enalbed/fastcgi.conf`
```
<IfModule mod_fastcgi.c>
  AddHandler fastcgi-script .fcgi
  #FastCgiWrapper /usr/lib/apache2/suexec
  FastCgiIpcDir /var/lib/apache2/fastcgi
</IfModule>
```

- 站点虚拟主机的配置如下 `/etc/apache2/site-enabled/default.conf`
```
<VirtualHost *:80>
	#ServerName www.example.com
	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/tp5/public
	DirectoryIndex index.php index.html
 	KeepAlive off
	<Directory "/var/www/tp5/public/">
		Options +FollowSymLinks
		Options +ExecCGI
		#AddHandler fastcgi-script .php
		AllowOverride All
		Require all Granted
	</Directory>
	ErrorLog ${APACHE_LOG_DIR}/error_ctc.log
	CustomLog ${APACHE_LOG_DIR}/access_ctc.log combined
</VirtualHost>
```

#### 当加上了 `AddHandler fastcgi-script .php` 时，html可正常访问，php文件访问被拒绝：`返回403`
```
Forbidden
You don't have permission to access /info.php on this server.
```
