### [官方文档](https://pip.pypa.io/en/stable/)

### 帮助文档
 + pip --help 可以查看pip的帮助文档
 + pip list --help 可以查看pip中某个子命令的帮助文档

### 常用命令
 命令|功能
 ---|---
 pip list | 列出当前python安装的第三方包
 pip list -o | 列出可以升级的第三方包
 pip config list | 查看pip的配置信息
 pip freeze > req.txt | 按照requirement格式生成已安装的包列表保存到req.txt文件中
 pip --proxy=http://user:pwd@server:port install package | 通过代理安装指定package
 pip install -r req.txt | 根据req.txt文件中的内容安装第三方包
 pip install -U package | 升级指定的package
 pip install package | 安装最新版本的package
 pip install pkg==1.0.5 | 安装指定版本的pkg
 pip install 'pkg>=1.0.5' | 安装不小于某个版本的pkg
 pip uninstall package | 卸载指定的package

### pip配置文件设置
|配置类型|Windows|Unix|
|---|----|----|
|per-venv|%VIRTUAL_ENV%\pip.ini|$VIRTUAL_ENV/pip.conf|
|per-user|%HOME%\pip\pip.ini|$HOME/.pip/pip.conf|
|site-wide|C:\ProgramData\pip\pip.ini|/etc/pip.conf|

在文件中添加如下内容：
```
[global]
index-url=http://mirrors.aliyun.com/pypi/simple/ # 这里使用的是阿里云的镜像源
proxy=http://username:passwd@proxy.server:port
trusted-host=mirrors.aliyun.com
```