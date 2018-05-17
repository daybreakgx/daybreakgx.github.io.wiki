### 帮助文档
 + pip --help 可以查看pip的帮助文档
 + pip list --help 可以查看pip中某个子命令的帮助文档

### 常用命令
 命令|功能
 ---|---
 pip list | 列出当前python安装的第三方包
 pip list -o | 列出可以升级的第三方包
 pip freeze > req.txt | 按照requirement格式生成已安装的包列表保存到req.txt文件中
 pip install -r req.txt | 根据req.txt文件中的内容安装第三方包
 pip install -U package | 升级指定的package
 pip uninstall package | 卸载执行的package
