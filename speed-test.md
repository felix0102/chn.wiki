###  install speed test OoklaServer
1. wget https://install.speedtest.net/ooklaserver/ooklaserver.sh
1. chmod a+x ooklaserver.sh
1. ./ooklaserver.sh install
1. sudo firewall-cmd --zone=public --add-port=8080/tcp --permanent
1. sudo systemctl restart firewalld.service

### Reference Link
- https://support.ookla.com/hc/en-us/articles/234578528-OoklaServer-Installation-Linux-Unix
