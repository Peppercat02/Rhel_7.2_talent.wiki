1. Be aware, This tuition is focus on installation of Shutter under RHEL 7.2.

shutter - GTK+2-based screenshot application written in Perl

    Distribution: CentOS 7
    Repository: Nux Dextop x86_64
    Package name: shutter
    Package version: 0.93
    Package architecture: noarch
    Package type: rpm
    Installed size: 16,10 MB
    Download size: 1,86 MB
    Binary package: shutter-0.93-1.el7.nux.noarch.rpm
    Source package: shutter-0.93-1.el7.nux.src.rpm

Shutter is a GTK+ 2.x based screenshot application written in Perl. Shutter covers all features of common command line tools like scrot or import and adds reasonable new features combined with a comfortable GUI using the GTK+ 2.x framework.

2. Since RPEL and NUX are required, we much create repolist.
3. First step, install RPEL
```
# yum-config-manager --add-repo=http://mirror01.idc.hinet.net/EPEL/7/x86_64/

Loaded plugins: langpacks, product-id
adding repo from: http://mirror01.idc.hinet.net/EPEL/7/x86_64/

[mirror01.idc.hinet.net_EPEL_7_x86_64_]
name=added from: http://mirror01.idc.hinet.net/EPEL/7/x86_64/
baseurl=http://mirror01.idc.hinet.net/EPEL/7/x86_64/
enabled=1
```
4. Second step, install NUX
```
# yum-config-manager --add-repo=http://li.nux.ro/download/nux/dextop/el7/x86_64/

Loaded plugins: langpacks, product-id
adding repo from: http://li.nux.ro/download/nux/dextop/el7/x86_64/

[li.nux.ro_download_nux_dextop_el7_x86_64_]
name=added from: http://li.nux.ro/download/nux/dextop/el7/x86_64/
baseurl=http://li.nux.ro/download/nux/dextop/el7/x86_64/
enabled=1
```
5.Third step, install shutter
```
# yum -y install shutter

Loaded plugins: langpacks, product-id, search-disabled-repos, subscription-manager
li.nux.ro_download_nux_dextop_el7_x86_64_                    | 2.9 kB  00:00:00     
mirror01.idc.hinet.net_EPEL_7_x86_64_                        | 4.3 kB  00:00:00     
(1/4): mirror01.idc.hinet.net_EPEL_7_x86_64_/group_gz        | 170 kB  00:00:00     
(2/4): mirror01.idc.hinet.net_EPEL_7_x86_64_/updateinfo      | 676 kB  00:00:00     
(3/4): mirror01.idc.hinet.net_EPEL_7_x86_64_/primary_db      | 4.4 MB  00:00:00     
(4/4): li.nux.ro_download_nux_dextop_el7_x86_64_/primary_db  | 1.6 MB  00:00:06     
Resolving Dependencies
--> Running transaction check
---> Package shutter.noarch 0:0.93.1-1.el7.nux will be installed
.......
--> Finished Dependency Resolution
Error: Package: shutter-0.93.1-1.el7.nux.noarch (li.nux.ro_download_nux_dextop_el7_x86_64_)
           Requires: perl(File::Copy::Recursive)
Error: Package: shutter-0.93.1-1.el7.nux.noarch (li.nux.ro_download_nux_dextop_el7_x86_64_)
           Requires: perl(Locale::gettext)
Error: Package: perl-Net-OAuth-0.28-2.el7.noarch (dl.fedoraproject.org_pub_epel_7_x86_64_)
           Requires: perl(Class::Data::Inheritable)
Error: Package: shutter-0.93.1-1.el7.nux.noarch (li.nux.ro_download_nux_dextop_el7_x86_64_)
           Requires: perl(File::Which)
Error: Package: perl-Net-OAuth-0.28-2.el7.noarch (dl.fedoraproject.org_pub_epel_7_x86_64_)
           Requires: perl(Class::Data::Inheritable) >= 0.06
 You could try using --skip-broken to work around the problem
 You could try running: rpm -Va --nofiles --nodigest
```
6. We found that perl packages are required, we have to google to find each of them.
7. Solve perl(File::Copy::Recursive)
```
# rpm -Uvh ftp://bo.mirror.garr.it/1/slc/centos/7.2.1511/os/x86_64/Packages/perl-File-Copy-Recursive-0.38-14.el7.noarch.rpm
Retrieving ftp://bo.mirror.garr.it/1/slc/centos/7.2.1511/os/x86_64/Packages/perl-File-Copy-Recursive-0.38-14.el7.noarch.rpm
warning: /var/tmp/rpm-tmp.iC2LfA: Header V3 RSA/SHA256 Signature, key ID f4a80eb5: NOKEY
Preparing...                          ################################# [100%]
	package perl-File-Copy-Recursive-0.38-14.el7.noarch is already installed
```
8. 
```
# yum-config-manager --add-repo=http://mirror.centos.org/centos/7.2.1511/os/x86_64/Packages/

Loaded plugins: langpacks, product-id
adding repo from: http://mirror.centos.org/centos/7.2.1511/os/x86_64/Packages/

[mirror.centos.org_centos_7.2.1511_os_x86_64_Packages_]
name=added from: http://mirror.centos.org/centos/7.2.1511/os/x86_64/Packages/
baseurl=http://mirror.centos.org/centos/7.2.1511/os/x86_64/Packages/
enabled=1

# rpm --import http://mirror.centos.org/centos/7.2.1511/os/x86_64/RPM-GPG-KEY-CentOS-7
```
9. It show how to solve this problem. I select no.4 selection.
```
     3. Disable the repository, so yum won't use it by default. Yum will then
        just ignore the repository until you permanently enable it again or use
        --enablerepo for temporary usage:

            yum-config-manager --disable mirror.centos.org_centos_7.2.1511_os_x86_64_Packages_

     4. Configure the failing repository to be skipped, if it is unavailable.
        Note that yum will try to contact the repo. when it runs most commands,
        so will have to try and fail each time (and thus. yum will be be much
        slower). If it is a very temporary problem though, this is often a nice
        compromise:

            yum-config-manager --save --setopt=mirror.centos.org_centos_7.2.1511_os_x86_64_Packages_.skip_if_unavailable=true

failure: repodata/repomd.xml from mirror.centos.org_centos_7.2.1511_os_x86_64_Packages_: [Errno 256] No more mirrors to try.
http://mirror.centos.org/centos/7.2.1511/os/x86_64/Packages/repodata/repomd.xml: [Errno 14] HTTP Error 404 - Not Found
```
10. 
```
# yum-config-manager --save --setopt=mirror.centos.org_centos_7.2.1511_os_x86_64_Packages_.skip_if_unavailable=true
```
11. 
```
https://pkgs.org/centos-7/nux-dextop-x86_64/shutter-0.93-1.el7.nux.noarch.rpm.html
```




Related URL: [Shutter Third Party Packages](http://shutter-project.org/downloads/third-party-packages/)
