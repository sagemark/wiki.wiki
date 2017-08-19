![EC2 intro](https://github.com/sagemark/wiki/blob/master/images/ec2-intro.jpg)

When launching a Windows instance, open up port 3389 for Remote Desktop. You'll need to generate a windows password from the instance menu.

When instance is in a state that ends with 'ing', you are being billed: stopping, pending, running, etc..

![](https://github.com/sagemark/wiki/blob/master/images/instance-store-volumes.jpg)
* included in cost of EC2 instance
* list of machines is not comprehensive

To ssh to instance
* chmod 600 to the pem file
* ssh -i ./ten-minute-tutorials.pem ec2-user@1.1.1.1

To list the mounted volumes (default for newly created instance)
```
[ec2-user@ip-172-31-41-206 ~]$ lsblk
NAME    MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
xvda    202:0    0   8G  0 disk 
└─xvda1 202:1    0   8G  0 part /
[ec2-user@ip-172-31-41-206 ~]$ 
```

List volumes after attaching an EBS volume
```
[ec2-user@ip-172-31-41-206 ~]$ lsblk
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
xvda    202:0    0    8G  0 disk 
└─xvda1 202:1    0    8G  0 part /
xvdf    202:80   0  100G  0 disk 
[ec2-user@ip-172-31-41-206 ~]$ 
```

Format newly mounted volume
```
[ec2-user@ip-172-31-41-206 ~]$ sudo mkfs -t ext4 /dev/xvdf
mke2fs 1.42.12 (29-Aug-2014)
Creating filesystem with 26214400 4k blocks and 6553600 inodes
Filesystem UUID: ef4cbefe-4ef6-4125-a29b-51205e8a220f
Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208, 
	4096000, 7962624, 11239424, 20480000, 23887872

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (32768 blocks): done
Writing superblocks and filesystem accounting information: done   
```

Mount the volume
```
[ec2-user@ip-172-31-41-206 ~]$ sudo mkdir -p /mnt/data
[ec2-user@ip-172-31-41-206 ~]$ sudo mount /dev/xvdf /mnt/data
[ec2-user@ip-172-31-41-206 ~]$ df
Filesystem     1K-blocks    Used Available Use% Mounted on
devtmpfs          499760      60    499700   1% /dev
tmpfs             508684       0    508684   0% /dev/shm
/dev/xvda1       8123812 1001424   7022140  13% /
/dev/xvdf      103081248   61044  97760940   1% /mnt/data
[ec2-user@ip-172-31-41-206 ~]$
```

![](https://github.com/sagemark/wiki/blob/master/images/ebs-snapshots.jpg)
![](https://github.com/sagemark/wiki/blob/master/images/ebs-snapshots-lifecycle.jpg)