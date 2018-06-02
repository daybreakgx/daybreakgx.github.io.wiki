### 1.冒号在shell脚本中表示空指令

所以:>file表示清空文件，下面这种形式用于注释一段代码块
```
:<<BLOCK
…
segment
…
BLOCK
```

### 2.shell特殊变量
|变量|说明|
|--|--|
|$0 | 当前脚本文件名|
|$n | 传递给脚本或函数的参数(1…9)|
|$# | 参数个数|
|$? | 上一个命令或函数的返回值，正常返回0|
|$* | 所有参数，个数可以超过九个|
|$@ | 所有参数|
|$$ | 当前进程的PID|

> $@和$*都表示传递给函数或脚本的所有参数，当它们两个不被双引号包含时，都以"$1" "$2" … "$n"的形式输出所有参数。

> 但是当它们被双引号包含时，"$*"以"$1 $2 … $n"的形式输出，而"$@"还是以"$1" "$2" … "$n"的形式输出。

### 3.字符串操作

```
str="abcdefg"
strlen=${#str}    # 7
echo ${str:3:$strlen}    # "defg"
```

### 4.export -n 删除指定环境变量

### 5.eval命令用法

```
num=0
eval port${num}=100
echo $port0  #100

port0=100
num=0
value="port${num}"
eval echo '$'"${value}" #100
echo ${!value}   #100
```

### 6. 十进制转十六进制

```
tmp=16
tmp=`printf "%x" $tmp`
```

### 7. 绑核命令
taskset -p cpumask pid
cpumask为2<<corenum,且为十六进制数

### 8. 循环读取文件内容

有三种方法

```
while read line
do
    echo $line
done < filename
```

```
cat filename|while read line
do
    echo $line
done
```

```
for line in `cat filename`
do
    echo $line
done
```

> for循环根据空白字符读取

> while循环根据换行符读取

### 9.  数组
bash只支持一维数组，数组使用括号表示，元素用空格隔开，如下所示
```
array_name=(value1 value2 … valuen)
```

读取数组元素值得一般格式为
```
${array_name[index]}
```

下标使用@或*可以获取数组中的所有元素，如
```
${array_name[@]}
```

获取数组长度的方法与获取字符串长度的方法相同，如下:
```
${array_name[*]}
```
