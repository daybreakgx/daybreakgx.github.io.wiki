- git stash

  保存当前工作进度，会把当前暂存区与工作区的修改保存到一个栈上。不添加任何参数是该命令等同于git stash push。

- git stash list

  显示当前所有保存的进度的列表。最近的一次是stash@{0}

- git stash show [<options>][<stash>]

  查看某一个保存进度的修改内容。

  不指定options时默认显示git diff --stat的内容，可以指定-p参数查看详细修改内容；options可选项与git diff命令一致。

  不指定stash时，默认显示最近一次的。

- git stash pop [--index] [stash]


  