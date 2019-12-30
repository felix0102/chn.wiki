###  查看磁盘信息
- lsblk
### 进行分区
- fdisk /dev/sda
- reboot
- mkfs -t ext4 /dev/sda4
- mount /dev/sda4 /home