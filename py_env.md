### 安装
pip install virtualenv

### 创建虚拟环境
virtualenv venv

> 默认情况下 venv中只安装了pip, wheel 和setuptools，如果需要其他第三方包，需要在venv中使用pip进行安装

### 进入虚拟环境
 + Linux: source venv/bin/activate
 + Windows: venv/Scripts/activate.bat

### 退出虚拟环境
 在虚拟环境交互界面中执行deactivate命令即可
