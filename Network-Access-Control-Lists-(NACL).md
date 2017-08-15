![NACL](https://github.com/sagemark/wiki/blob/master/images/network-access-control-lists.jpg)

Create NACL and associate to subnets
![Create NACL](https://github.com/sagemark/wiki/blob/master/images/create-nacl.jpg)

Newly created (non-default) NACL defaults to deny all inbound and outbound traffic; now that this NACL is associated with subnets, no traffic can enter or leave those subnets
![NACL default](https://github.com/sagemark/wiki/blob/master/images/nacl-default.jpg)

Configure ports 80 and 443 to be accessible from internet
![NACL inbound](https://github.com/sagemark/wiki/blob/master/images/nacl-inbound.jpg)

Configure outbound traffic on the ephemeral port range.
![NACL outbound](https://github.com/sagemark/wiki/blob/master/images/nacl-outbound.jpg)
* An ephemeral port is a short-lived endpoint that is created by the operating system when a program requests any available user port. The operating system selects the port number from a predefined range, typically between 1024 and 65535, and releases the port after the related TCP connection terminates.