### yum 查看已经安装的软件

- yum list installed



### 新建 /etc/yum.repos.d/google-chrome.repo,写入如下内容:
```
[google-chrome]
name=google-chrome
baseurl=http://dl.google.com/linux/chrome/rpm/stable/x86_64
enabled=1
gpgcheck=1
gpgkey=https://dl.google.com/linux/linux_signing_key.pub
```
- yum -y install google-chrome-stable --nogpgcheck