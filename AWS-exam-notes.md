IAM

IAM allows you to manage users and their level of access to the AWS Console. 

* Centralized control of your AWS account
* Shared access to your AWS account
* Granular Permissions
* Identity Federation (including Active Directory, Facebook, etc)
* Multifactor authentication
* Provide temporary access for users/devices and services where necessayr
* Allows you to se up your own password rotation policy
* Integrates with many AWS services
* Support PCI DSS Compliance
* IAM is universal - spans regions
* API access
  * Use access key ID and Secret access key
* Console access
  * Use user name and password
* Always set up multi-factor authentication on root account

Terms
* Users - end users
* Groups - collections of users
* Roles - create roles and assign them to AWS resources
* Policies - a document that defines 1 or more positions (can attach to users, groups, and roles)

Power user access - allows access to all AWS services except the management of groups and users within IAM.

S3 - Simple storage service
* Object based
* data is spread across multiple devices and facilities
* 0 bytes to 5TB
* unlimited storage
* files stored in buckets
* S3 is a universal name space, must be unique globally
* Example bucket: https://s3-eu-west-1.amazonaws.com/acloudguru
* get HTTP status 200 when bucket is successfully uploaded
* simple key value storage 
  * version id
  * metadata - data about data
  * subresources 
    * access control lists
    * torrent (bit torrent protocol)
* Build for 99.99% availability for the S3 platform
* Amazon guarantee 99.9% availability
* Amazon guarantees 99.999999999% durability for S3 information (remember 11 x 9's)
* tiered storage availability
* lifecycle managment
* versioning
* encryption
* secure data using ACLs and bucket policies

For versioning if you have 2 versions of a file at 18k and 22k, the bucket is actually taking up 40K

Deleted buckets that are versioned can be restored by showing versions AND deleting the version with the delete marker

S3 versioning
* Stores all versions of an object (all writes and delete also)
* Great back-up tool
* Once enabled, it cannot be disabled, only suspended
* Integrates with lifecycle rules
* Versioning's MFA delete capability, which uses MFA, can be used to provide an additional layer of security.

Cross region replication
* It applies to objects added to bucket after replication configured, not existing items
* versioning needs to be enabled on source and destination buckets
* source and destination buckets cannot be in same regions
* Deleting a delete marker or deleting a version of an object will not replicate to other bucket

Lifecycle
* can be used in conjunction with versioning
* can be applied to current and previous versions
* Following actions can be done 
  * Transitions to Standard -IA storage class 30 days after creation data (must be 128 kb)
  * Archive to Glacier 30 days after IA (if applicable)
  * permanently delete

[S3 Storage Tier/Classes](https://aws.amazon.com/s3/storage-classes/)
* S3
* S3 - IA (infrequently accessed)
* Reduced redundancy storage (99.99% durability) - use for stuff that can be regenerated
* Glacier - 3 to 5 hrs to restore from Glacier

Securing buckets
* by default all newly created buckets are private
* you can setup access control to your buckets using:
  * bucket policies
  * access control lists
  * can be configured to create access logs with log all requests made to s3 bucket

Encryption
* In transit
  * SSL/TLS
* At rest
  * server side encryption
    * S3 managed keys - SSE-S3
    * AWS Key management service, managed keys SSE-KMS (provides audit trail)
    * Server side encryption with customer provided keys - SSE-C
  * client side encryption

AWS Storage Gateway

A service that connects an on-premises software appliance with cloud-based storage to provide seamless and secure integration between an organization's on-premises IT environment and AWS's storage infrastructure. The service enables you to securely store data to the AWS cloud for scalable and cost-effective storage.

AWS storage gateway's software appliance is available for download as a VM image that you install on a host in your datacenter. It supports either VMware ESXi or Microsoft Hiper-V. Once you've installed your gateway and associated it with your AWS account through the activation process, you an use the AWS management console to create the storage gateway option that is right for you.

* File Gateway (NFS) - flat files in S3
* Volumes Gateway (iSCSI)
  * stored volumes - all stored on premises
  * cached volumes 
* Tape Gateway (VTL) - virtual tape library

File gateway
files stored in S3, accessed through NFS mount point


Region
* A geographical area
* Each region consists of 2 or more Availability Zones (Data Center)

Cloudfront
* Edge location - location where content will be cached (separate from AWS region/az)
* Origin - origin of all files the CDN will distribute. This can be an
  * S3 Bucket
  * EC2 instance
  * ELB or Route 53
* Distribution - name given the CDN which consists of a collection of Edge locations
  * Web distribution - used for websites
  * RTMP - used for media streaming

Can secure Cloudfront with signed urls or cookies

Edge locations are read and write, objects are cached for TTL.
* put to an edge location will push object up to origin
* you can clear cached objects but you will be charged

Cloudfront can be used to deliver your entire website, including dynamic, static, streaming, and interactive content using a global network of edge locations. Requests for your content are automatically routed to the nearest edge location, so content is delivered with the best possible performance. 

Countries can be whitelisted/blacklisted in Cloudfront config

Create Invalidation that stops caching on edge locations (cost associated with it)

It is optimized to work with 
* S3
* EC2
* ELB
* Route 53



Edge location
* Content delivery endpoint for CloudFront
* Caches large media objects in cloud

Virtual private cloud
* Virtual data center where you deploys assets

Route 53
* DNS service
* Named after Route 66 (53 is the DNS port)

Cloud Front
* Numerous edge locations that cache media

Direct Connect
* Connect physical data center to AWS over phone line

EC2
* virtual machines in the cloud

Elastic Beanstalk

Lambda
* Serverless


