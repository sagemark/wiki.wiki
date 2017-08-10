Terminology
* IAM - [Identity and access Management](https://console.aws.amazon.com/iam/home#/home)
  * Protect master account (root)*
  * Leverage groups
  * Grant least privilege
  * Implement strong password policy
  * Leverage roles for cross-account access
  * Use deny statements for added security
  * Multiple accounts for isolation
    * dev, prod, etc...
* S3 - Simple Storage Service
* Each Region contains 2 or more availability zones for redundancy
* ARN - Amazon resource name
  * arn:partion:service:region:account-id:resourceType/resource
  * arn:aws:rds:us-west-2:123345555:db:mysql-db
* VPC - [Virtual private cloud](https://console.aws.amazon.com/vpc/home)
  * Create Subnets on VPC
  * 10.2.0.0/24 represents 10.2.0.0 to 10.2.0.255 (24 stands for 24 bits)
  * 10.2.0.0/16 represents 10.2.[0-255].[0-255]
  * Route table is tied to VPC
    * Adding 0.0.0.0/0 enables public access after the Internet gateway is attached to the VPC
* NACL - Network Security Group is applied to a subnet
  * stateless - need to specify inbound and outbound rules

* Security group is applied to an instance
  * stateful (security group recognizes that outgoing traffic is in response to packets that are initiated on 80 and 443)

* EC2 - Elastic Cloud Compute
  * Virtual machines
    * disposable
    * launch 1 to 1000s
  * 1 machine is called an instance
  * From instance you can hit http://169.254.169.254/latest/meta-data/ to retrieve instance info
* Instance metadata service
  * Log into launched instance with cert: ssh -i aws-live-lessons.pem ec2-user@[public ip]

* EBS - Elastic Block Store
  * Magnetic volumes
  * General purpose [SSD](https://en.wikipedia.org/wiki/Solid-state_drive)
  * Provisioned IOPS SSD

* AMI - Amazon machine image
  * bit for bit copy of root volume
  * stored in s3 (no direct access)
  * launch clones of original

* # Ten minute tutorials
  * [Launch a linux instance](https://github.com/sagemark/wiki/wiki/Launch-a-Linux-Virtual-Machine)


