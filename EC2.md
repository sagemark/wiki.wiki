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