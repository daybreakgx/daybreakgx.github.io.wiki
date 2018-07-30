### 1. 绑核命令

`taskset -p cpumask pid`

cpumask为2<<corenum,且为十六进制数


### 2. xargs命令

`xargs [option] [command [initial_args]]`

xargs命令从标准输入读取内容，根据空白字符或换行符将内容分割，将分割后的内容作为command的参数，命令会根据分割后的列表内容可能会执行多次。
