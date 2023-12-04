# Kamailio Installation on Debian 12 By apt package manager 

- We are using [Debian 12 on DigitalOcean](https://m.do.co/c/fbdbc4af4eaf) for this setup
- We are using Kamailio57 

Refer to https://deb.kamailio.org/ for getting the repo based on your distro

``` 
wget -O- https://deb.kamailio.org/kamailiodebkey.gpg | sudo apt-key add -
vim /etc/apt/sources.list
```
```
deb     http://deb.kamailio.org/kamailio57 bookworm main
deb-src http://deb.kamailio.org/kamailio57 bookworm main
```

***

Kamailio Installation:

```
apt update
apt -y install kamailio kamailio-mysql-modules
```


***

Check Kamailio Module:
To check all kamailio Module use this command
```
apt search kamailio
```
For example to install kamailio websocket:
```
apt install kamailio-websocket-modules
```

***

Configuration files are located in /etc/kamailio/ folder.


***
# Kamailio Installation from Source Code on Rocky Linux 9 

