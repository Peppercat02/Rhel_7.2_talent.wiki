The most critical issue is to disable Network Manager to stop problems with bridged based networking.
Therefore, there are two ways to do:
1. Stop Network Manager
```
# systemctl stop NetworkManager
```
2. Add NM_CONTROLLED=no in ifcfg-xxx, for instance:
```
DEVICE=br0
TYPE=Bridge
IPADDR=192.168.1.1
NETMASK=255.255.255.0
ONBOOT=yes
BOOTPROTO=none
NM_CONTROLLED=no
DELAY=0
```


Related URL: http://www.lijyyh.com/2015/12/linux-kvm-set-up-linux-kvm.html

Related URL: https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Deployment_Guide/s2-networkscripts-interfaces_network-bridge.html

Related URL: https://www.cyberciti.biz/faq/rhel-linux-kvm-virtualization-bridged-networking-with-libvirt/