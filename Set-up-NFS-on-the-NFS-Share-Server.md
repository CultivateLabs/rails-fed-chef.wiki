### Create a filesystem:

`sudo mkfs.ext4 /dev/xvdb`

### Edit fstab

`sudo vim /etc/fstab`

*Add to the end:*

`/dev/xvdb       /mnt/nfsshare   ext4    defaults        0       2`

### Reboot

`sudo reboot`
