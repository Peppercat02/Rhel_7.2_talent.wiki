## Install oVirt Engine
```
# yum -y install http://resources.ovirt.org/pub/yum-repo/ovirt-release40.rpm
# yum -y install ovirt-engine`
```

## Install oVirt Node 
```
# yum -y install http://resources.ovirt.org/pub/yum-repo/ovirt-release40.rpm
# yum -y install vdsm
```

## Install oVirt User Postal
```
# rpm -qd ovirt-engine-extension-aaa-ldap
# yum -y install ovirt-engine-extension-aaa-ldap.noarch
# yum -y install ovirt-engine-extension-aaa-ldap-setup
# ovirt-engine-extension-aaa-ldap-setup
```
---
http://www.linuxtechi.com/install-configure-ovirt-4-0-on-centos7-rhel7/
https://www.server-world.info/en/note?os=CentOS_7&p=ovirt&f=2
http://lists.ovirt.org/pipermail/users/2016-September/042956.html