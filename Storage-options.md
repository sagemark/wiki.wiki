![](https://github.com/sagemark/wiki/blob/master/images/storage-options.jpg)

* Free means included with price of machine
* Ephemeral means that the storage is gone when machine is stopped or terminated
* EBS volumes are "attached" to instance and thus are independent of the EC2 instance
* EBS volumes are created per availability zones

![](https://github.com/sagemark/wiki/blob/master/images/storage-gateway.jpg)

* Storage gateway is good when you have a lot of files/data stored locally but are not ready to move to cloud
* Good Disaster Recovery Solution

![](https://github.com/sagemark/wiki/blob/master/images/simple-storage-intro.jpg)

* Pay for what you use
* Mutipart upload required because upload limit is less than Object size limit

![](https://github.com/sagemark/wiki/blob/master/images/storage-vs-block.jpg)

![](https://github.com/sagemark/wiki/blob/master/images/bs-with-resource-policies.jpg)

![](https://github.com/sagemark/wiki/blob/master/images/bucket-read-policy.jpg)

![](https://github.com/sagemark/wiki/blob/master/images/cross-account-bucket-policy.jpg)

![](https://github.com/sagemark/wiki/blob/master/images/amazon-glacier-intro.jpg)

![](https://github.com/sagemark/wiki/blob/master/images/lifecycle-rules.jpg)

Scenario above is 
* Everything in S3 under the 'logs/' key will be archived in Glacier after 7 days
* After 2600 days, it will be deleted from Glacier

* S3
  * STANDARD
  * STANDARD_IA (infrequently accessed) lower price
* GLACIER
