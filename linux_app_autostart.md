> `操作系统: Ubuntu16.04`

## 一: 修改/etc/rc.local文件

+ 在rc.local中exit 0 语句之前添加需要自启动软件或脚本的调用即可。
+ 注意rc.local中的第一行是#!/bin/bash -e, 使用的是-e参数,表示脚本中每一个命令执行完成后到要检查$?的值,如果不为0,则脚本会退出,不再执行后续的内容
+ 在该文件中添加执行命令时,尽量使用绝对路径

```
root:/etc$ ll rc.local
-rwxr-xr-x 1 root root 386 Jan 28  2018 rc.local*
root:/etc$ 
```

rc.local文件内容如下：
```
root:/etc/rc5.d$ cat /etc/rc.local 
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

/usr/local/bin/ssr start

exit 0
root:/etc/rc5.d$
```

操作系统中的runlevel为5, 系统中rc.local是个普通文件不是链接，该文件的执行是在/etc/rc5.d/S05rc.local中调用的。S05rc.local是个软链接文件，指向/etc/init.d/rc.local，文件内容如下:
```
root:/etc/rc5.d$ cat /etc/init.d/rc.local 
#! /bin/sh
### BEGIN INIT INFO
# Provides:          rc.local
# Required-Start:    $all
# Required-Stop:
# Default-Start:     2 3 4 5
# Default-Stop:
# Short-Description: Run /etc/rc.local if it exist
### END INIT INFO


PATH=/sbin:/usr/sbin:/bin:/usr/bin

. /lib/init/vars.sh
. /lib/lsb/init-functions

do_start() {
	if [ -x /etc/rc.local ]; then
	        [ "$VERBOSE" != no ] && log_begin_msg "Running local boot scripts (/etc/rc.local)"
		/etc/rc.local
		ES=$?
		[ "$VERBOSE" != no ] && log_end_msg $ES
		return $ES
	fi
}

case "$1" in
    start)
	do_start
        ;;
    restart|reload|force-reload)
        echo "Error: argument '$1' not supported" >&2
        exit 3
        ;;
    stop|status)
        # No-op
        exit 0
        ;;
    *)
        echo "Usage: $0 start|stop" >&2
        exit 3
        ;;
esac
root:/etc/rc5.d$ 
```

### 二: 采用chkconfig命令

Ubuntu系统中默认没有包含chkconfig命令,可以使用如下命令进行安装
```
apt-get install sysv-rc-conf
ln -s /usr/sbin/sysv-rc-conf /usr/sbin/chkconfig
```

安装后可以使用该命令对已有的启动项进行配置,不能新增和删除启动项.

`chkconfig --level level service on|off`

