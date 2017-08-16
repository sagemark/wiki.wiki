![Instance Metadata Service](https://github.com/sagemark/wiki/blob/master/images/instance-metadata-service.jpg)

Example usage
```
[ec2-user@ip-10-2-0-228 ~]$ curl http://169.254.169.254/latest/meta-data/
ami-id
ami-launch-index
ami-manifest-path
block-device-mapping/
hostname
iam/
instance-action
instance-id
instance-type
local-hostname
local-ipv4
mac
metrics/
network/
placement/
profile
public-hostname
public-ipv4
public-keys/
reservation-id
security-groups
services/
[ec2-user@ip-10-2-0-228 ~]$ curl http://169.254.169.254/latest/meta-data/instance-id
i-0f72a13f95c44fdad
[ec2-user@ip-10-2-0-228 ~]$ export instanceId=$(curl http://169.254.169.254/latest/meta-data/instance-id)
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100    19  100    19    0     0   7013      0 --:--:-- --:--:-- --:--:--  9500
[ec2-user@ip-10-2-0-228 ~]$ echo $instanceId
i-0f72a13f95c44fdad
[ec2-user@ip-10-2-0-228 ~]$ 
```