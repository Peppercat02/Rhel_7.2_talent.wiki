1. Download virtualbox repos for CentOS/RHEL Systems.
```
# cd /etc/yum.repos.d/

# wget http://download.virtualbox.org/virtualbox/rpm/rhel/virtualbox.repo
```
2. CentOS/RHEL Users also need to add EPEL yum repository using one of following command.
```
# rpm -Uvh http://epel.mirror.net.in/epel/7/x86_64/e/epel-release-7-8.noarch.rpm
```
3. Install Required Packages
Before installing VirtualBox make sure to install all required packages to run VirtualBox like kernel-headers, kernel-devels etc. Use following command to install required packages.
```
# yum install -y gcc make patch  dkms qt libgomp
# yum install -y kernel-headers kernel-devel fontforge binutils glibc-headers glibc-devel
```
4. Start to install Virtual
```
# yum install -y VirtualBox-5.1
```
5. Done!!!



Related URL: http://tecadmin.net/install-oracle-virtualbox-on-centos-redhat-and-fedora/#