- git stash

  保存当前工作进度，会把当前暂存区与工作区的修改保存到一个栈上。不添加任何参数是该命令等同于git stash push。

- git stash list

  显示当前所有保存的进度的列表。最近的一次是stash@{0}

- git stash show [\<options\>][\<stash\>]

  查看某一个保存进度的修改内容。

  不指定options时默认显示git diff --stat的内容，可以指定-p参数查看详细修改内容；options可选项与git diff命令一致。

  不指定stash时，默认显示最近一次的。

- git stash pop [--index] [stash]

  不指定--index参数时，会把保存的进度信息全部恢复到工作区；如果指定了该参数，会把原来暂存区的修改恢复到暂存区。恢复成功后会将栈中的数据删除。
  
  恢复数据时如果有冲突时会恢复失败，不会删除栈中的信息，需要手动解决冲突后，调用git stash drop命令删除

- git stash apply [--index] [stash]

  和pop功能类似，只是不会自动删除栈中的信息。同时，apply支持恢复git stash push和git stash create两种类型的数据。

- git stash drop [stash]

  删除栈中的指定数据

- git stash clear

  删除栈中的所有信息

- git stash branch \<branchname\> [stash]

  创建一个新的分支，检出栈中的指定的数据，然后删除栈中的数据。这种方式避免了产生冲突。

- git clean

  清理工作目录。
    + \-f 表示强制操作
    + \-d 表示移除工作目录中的所有未跟踪文件及空的子目录
    + \-n 表示执行之前打印具体执行了哪些操作
    + \-x 表示移除git忽略配置中匹配的文件