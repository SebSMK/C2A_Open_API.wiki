$ sudo apt-get install nfs-common  
$ sudo mkdir _efs-mount-point_  

edit /etc/fstab

_efs_mount-target-DNS:/_ _efs-mount-point_ nfs4 nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,_netdev 0 0  

create security group:  
[https://docs.aws.amazon.com/efs/latest/ug/accessing-fs-create-security-groups.html](https://docs.aws.amazon.com/efs/latest/ug/accessing-fs-create-security-groups.html)

... and associate this group to your EFS instance (EFS console -> Manage file system access)

$ sudo mount -a