> OS: Ubuntu 16.04

大部分情况是由于github账号没有设置ssh公钥信息导致的。 

登录GitHub后，在[Setting] --> [SSH and GPG keys]--> [New SSH key] 中将系统中的id_rsa.pub的内容添加即可。

系统中id_rsa.pub的位置为: ~/.ssh/id_rsa.pub

如果系统中没有该文件，使用
```
ssh-keygen -t rsa
```
命令，一路回车，生成即可。
