``` 
vim /etc/apt/sources.list
```
```
deb     http://deb.kamailio.org/kamailio55 buster main
deb-src http://deb.kamailio.org/kamailio55 buster main
```

***

Kamailio Installation:

```
apt update
apt install default-mysql-server
apt install kamailio kamailio-mysql-modules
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

```
vim /etc/kamailio/kamctlrc
```
Change DB Engine to MYSQL
```
 DBENGINE=MYSQL
```
Set DB Password 
```
 DBRWPW="kamailiorw"
```
