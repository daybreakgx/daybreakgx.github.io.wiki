### 1. 绑核命令

`taskset -p cpumask pid`

cpumask为2<<corenum,且为十六进制数


### 2. xargs命令

`xargs [option] [command [initial_args]]`

xargs命令从标准输入读取内容，根据空白字符或换行符将内容分割，将分割后的内容作为command的参数。xargs的默认命令为echo

生成command命令行时，会一直添加参数直到读取到结束符为止(指定了-n 或 -L 选项除外)

如果使用默认的空白分割符时，如果input中包含空白符，可以使用单双引号或反斜杠保护input中的空白符。

选项 | 说明
----|----
-0 或 --null | 将xargs的分隔符由空白字符修改为null(\0)，并且不再特殊处理单双引号和反斜杠字符。该选项适用于输入的内容中包含空白，引号和反斜杠的情况。find命令的-print0参数会产生这种类新的输入
-a file 或 --arg-file=file | 从指定文件中读取内容
-d delim | 自定义分割符
-E eof_str 或 -e[eof_str] 或--eof=eof_str | 修改结束符为eof_str
-I replace_str 或 -i[replace_str] | 指定一个替换字符串，这个字符串在xargs扩展时会被替换掉，当-I与xargs结合使用，每一个参数命令都会被执行一次，使用-i时如果不指定replace_str默认为 {}
-n max_args | 执行每次执行的command包含多少个参数
-t | 表示先打印命令再执行
-r | no-run-if-empty 当xargs的输入为空的时候则停止xargs，不会执行该输入为空的命令
-L max_lines | 命令行的最长字符数，指的是xargs后面那个命令的最大命令行字符数，不包含空白字符
-s max_lines | 与 -L类似，包含空白字符
-x | exit的意思，主要是配合-s使用，满足最长限制后退出

### 3. 路由操作

+ 添加路由 `route add -net 192.0.0.0 netmask 255.0.0.0 gw x.x.x.x`

### 4. 显示文件中某些行
+ 从3000行开始,显示1000行,即显示3000 - 3999行

`cat filename |tail -n +3000 |head -n 1000`
+ 显示1000行到3000行

`cat filename |head -n 3000 |tail -n +1000`