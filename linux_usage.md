### 1. 绑核命令

`taskset -p cpumask pid`

cpumask为2<<corenum,且为十六进制数


### 2. xargs命令

`xargs [option] [command [initial_args]]`

xargs命令从标准输入读取内容，根据空白字符或换行符将内容分割，将分割后的内容作为command的参数，命令会根据分割后的列表内容可能会执行多次。

选项 | 说明
----|----
-0 --null | 将xargs的分隔符由空白字符修改为null(\0)，并且不再特殊处理单双引号和反斜杠字符。该选项适用于输入的内容中包含空白，引号和反斜杠的情况。find命令的-print0参数会产生这种类新的输入
