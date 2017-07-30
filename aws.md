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
  * stateless
* Security group is applied to an instance
  * stateful (security group recognizes that outgoing traffic is in response to packets that are initiated on 80 and 443)

