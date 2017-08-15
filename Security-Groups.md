![Security Groups](https://github.com/sagemark/wiki/blob/master/images/security-groups.jpg)
* sg-ihgfdcba refers to an Amazon security group

* NACL are stateless and applied to subnet
* Security groups are stateful and apply to individual EC2 instances 

Create security group and set up ports for inbound rules
![Security Groups](https://github.com/sagemark/wiki/blob/master/images/security-inbound.jpg)
* Outbound rules do not need to be specified because security groups are stateful

Create a security group to ssh from your computer
![SSH from my ip](https://github.com/sagemark/wiki/blob/master/images/ssh-from-my-ip.jpg)

Change security groups on an instance
![Change security groups](https://github.com/sagemark/wiki/blob/master/images/change-security-groups.jpg)