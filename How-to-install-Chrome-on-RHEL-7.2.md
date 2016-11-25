1. create a yum repo source name **google-x86_64.repo**
```
# vim google-x86_64.repo 
[google_chrome_64]
name=Google_chrome_x86_64
baseurl=http://dl.google.com/linux/rpm/stable/x86_64
enabled=1
gpgcheck=1
gpgkey=https://dl-ssl.google.com/linux/linux_signing_key.pub
```
2. Run install
```
# yum -y install google-chrome-stable
```
3. Enjoiy!!!

Related URL: http://tecadmin.net/install-google-chrome-in-centos-rhel-and-fedora/