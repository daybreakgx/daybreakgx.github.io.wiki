### 使用mysql -h ip -P 3306 -uroot -p命令远程登录mysql是出现以下错误

ERROR 1130 (HY000): Host 'xx.xx.xx.xx' is not allowed to connect to this MySQL server

由于MySql数据默认设置的bind_address为127.0.0.1, 只需要将该配置从配置文件中删除(5.7 在 /etc/mysql/mysql.conf.d/mysqld.cnf)，然后重启mysql服务即可。

### ERROR 1130 (HY000): Host 'xx.xx.xx.xx' is not allowed to connect to this MySQL server

由于MySql未对用户设置远程访问权限导致的。默认所有用户都不能远程访问。

方法一： 授权

在服务端执行以下命令
```
grant all privileges on *.* to 'root'@'%' identified by 'password';
flush privileges;
```
+ all表示所有权限即select, delete, insert, update等， 也可以单独指定某项或某几项
+ *.* 表示访问任意数据库的任意表，可以修改为db_name.tbl_name
+ root代表远程登录使用的用户名
+ %代表允许任意ip登录，也可以修改成指定的ip
+ password代表远程登录时使用的密码
+ flush privileges 让权限立即生效

> 取消授权: revoke all privileges on \*.\* from 'root'@'%';

> 查看授权: show grants;   show grants for user@ip;

方法二: 该表
```
use mysql;
update user set host = '%' where user = 'root';
```


