###  Protecting Data on NVMe Devices

### Raid 10
-  sudo mdadm --create /dev/md0 --raid-devices=8 --level=10 /dev/nvme0n1 /dev/nvme1n1 /dev/nvme2n1 /dev/nvme3n1 /dev/nvme4n1 /dev/nvme5n1 /dev/nvme6n1 /dev/nvme7n1

### Reference Link
- https://docs.cloud.oracle.com/iaas/Content/Compute/References/nvmedeviceinformation.htm
- https://blog.csdn.net/Catsoup/article/details/87342016