> 操作系统 Ubuntu 16.04

[5.7官方文档](https://dev.mysql.com/doc/refman/5.7/en/)

### 安装
+ 查看mysql是否安装: dpkg --list|grep -i mysql
+ 安装mysql: sudo apt-get install mysql-server mysql-client
+ 查看mysql服务状态: systemctrl status mysql.service
+ 重启mysql: systemctrl restart mysql.service

### 配置文件
文件路径| 说明
-------|-----
etc/my.cnf| 全局选项
etc/mysql/my.cnf| 全局选项
SYSCONFDIR/my.cnf| 全局选项
$MYSQL_HOME/my.cnf| Server-specific option(server only)
defaults-extra-file| 启动参数中 --defaults-extra-file 指定的文件
～/.my.cnf | 某个用户的特定选项
～/.mylogin.cnf | 某个用户的登录路径选项（仅限客户端）

[官方文档路径](https://dev.mysql.com/doc/refman/5.7/en/option-files.html)

> 如果有多个相同的配置内容时，通常情况下，后面的配置内容会覆盖前面的



