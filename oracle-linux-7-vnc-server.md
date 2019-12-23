##Oracle Linux 7安装图形界面和tigervnc-server。

### 安装，使用root用户执行，

- yum groupinstall 'Server with GUI'
- yum install -y tigervnc-server
- systemctl set-default graphical.target

### 配置，使用一般用户执行，

- vncserver
设置密码，设置仅显示为n。

- export DISPLAY=<HOSTNAME>:1

### 打开防火墙5901端口。

### 安装vncviewer，下载地址为TigerVNC。

### 打开vncviewer，输入远程服务器的ip:1，输入第2步设置的密码访问。