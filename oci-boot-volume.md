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
- fstab  /dev/sda4 /home defaults 0 0
### Reference Link
- [linux fstab](https://qiita.com/chinaperfirect/items/a525e4db0fae036b94f5)
- [ext4&xfs](https://blog.csdn.net/zhouchang3/article/details/52996100)