### SSH登录时开启密码登录模式
- 修改/etc/ssh/sshd_config文件 PasswordAuthentication no ->  PasswordAuthentication yes

### 允许root用户远程登录
- PermitRootLogin yes

### 允许无密码登录
- PermitEmptyPasswords


### 客户端是putty
- 那么请确认”尝试’智能键盘’认证（SSH-2）”的勾是否有去掉!!!!

### 重启ssh服务即可
service sshd restart

### Reference Link
- https://www.cnblogs.com/chenfangzhi/p/10926641.html