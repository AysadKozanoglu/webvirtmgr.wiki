## 1. Installation

### tested On ubuntu 16.04 (prod) 
### tested debian jessie 8.10 (prod)
### tested debian Stretch 9 (prod)

info: next steps installs webvirtMgr and KVM host server on the same server

#### part 1
oneliner kickstart auto installer script part1 (recommended)
```
 wget -O part1.sh https://git.io/fpAJH && sh part1.sh
```

#### part 2 
(after reboot)

oneliner kickstart auto installer script part2 (recommended)
```
wget -O part2.sh https://git.io/fpAJA && sh part2.sh
```
#### part 2 - finalize
```
# set your username / password for webvirtMgr
# yes
/var/www/webvirtmgr/manage.py syncdb

# initial collection
# yes
/var/www/webvirtmgr/manage.py collectstatic

chown -R www-data:www-data /var/www/webvirtmgr
```
#### part 2 start services
```
# webvirtmgr-console (novnc) run as user www-data 
sudo  -u www-data bash -c "/usr/bin/python /var/www/webvirtmgr/console/webvirtmgr-console >> /var/www/webvirtmgr/webService.log 2>&1 &" 

# webvirt WEBGUI run as user www-data 
sudo  -u www-data bash -c "/usr/bin/python /var/www/webvirtmgr/manage.py runserver 127.0.0.1:8000 >> /var/www/webvirtmgr/webService.log 2>&1 & "
```

ready to go. login to your webgui panel with ip or fqdn

[see screenshots](https://github.com/AysadKozanoglu/webvirtmgr/wiki/screenshots)

### Troubleshoot

fixing the authentication error (unix socket)
```
 authentication unavailable: no polkit agent available to authenticate action 'org.libvirt.unix.manage' 
```
then edit ```/etc/libvirt/libvirtd.conf``` and set auth_unix_rw to none  
```
auth_unix_rw = "none"
```
restart libvirtd
```
/etc/init.d/libvirtd restart
```