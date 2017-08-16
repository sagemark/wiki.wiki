![VPC](https://github.com/sagemark/wiki/blob/master/images/vpc-intro.jpg)

The number after the slash represents the number of consecutive 1's in the subnet mask. For example, 192.168.10.0/24 is equal to the network 192.168.10.0 with a 255.255.255.0 subnet mask. If you convert 255.255.255.0 to binary, you end up with 24 consecutive 1's.

IP address ranges 10.0.0.0 – 10.255.255.255, 172.16.0.0 – 172.31.255.255, 192.168.0.0 – 192.168.255.255 
and 224.0.0.0 - 239.255.255.255 are reserved IP Addresses for private internet use.

Need to attach subnets before you can launch any EC2 instances

![Create subnet](https://github.com/sagemark/wiki/blob/master/images/create-subnet.jpg)

Notice that 551 ip addresses are available instead of 256
* First 4 reserved by AWS for routing and local vpc dns
* Last 1 reserved by AWS (255) not used by AWS

![Created subnet](https://github.com/sagemark/wiki/blob/master/images/created-subnet.jpg)

Create Internet Gateway

![Created subnet](https://github.com/sagemark/wiki/blob/master/images/create-internet-gateway.jpg)

Attach gateway to route tables

![Attach to route tables](https://github.com/sagemark/wiki/blob/master/images/attach-routes-to-internet-gateway.jpg)

Auto assign ips for public availability

![Auto assign](https://github.com/sagemark/wiki/blob/master/images/auto-assign-ips.jpg)