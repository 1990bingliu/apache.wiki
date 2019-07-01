### a2enmod命令开启或关闭apache2模块

* 开启某个模块使用 `$ a2enmod <mod>`

```
#开启 mod_rewrite 模块使
$ a2enmod rewrite
```

* 禁用某个模块使用 `$ a2dismod <mod>`
```
$ a2dismod rewrite
```

### a2ensite/a2dissite命令开启或关闭一个站点配置

### a2enconf/a2disconf 命令启用或关闭一个配置文件