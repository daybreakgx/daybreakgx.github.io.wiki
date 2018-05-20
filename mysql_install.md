> 操作系统 Ubuntu 16.04

### 安装
查看mysql是否安装: dpkg --list|grep -i mysql
安装mysql: sudo apt-get install mysql-server mysql-client
查看mysql服务状态: systemctrl status mysql.service
重启mysql: systemctrl restart mysql.service