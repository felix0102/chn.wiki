###  查看磁盘信息
- lsblk
### 进行分区
- fdisk /dev/sda
- reboot
- cp -R /home/opc /tmp
- mkfs -t ext4 /dev/sda4
- mount /dev/sda4 /home
- cp -R /tmp/opc /home
- chown -R opc:opc /home/opc
