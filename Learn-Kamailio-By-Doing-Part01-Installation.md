### [Related Video Tutorial](https://www.patreon.com/posts/learn-kamailio-1-94086770?utm_medium=clipboard_copy&utm_source=copyLink&utm_campaign=postshare_creator&utm_content=join_link)

## On Debian 12 By apt package manager 

-  [Debian 12 on DigitalOcean](https://m.do.co/c/fbdbc4af4eaf) 
-  Kamailio version 57 

### Step 1: Identify the version  
Refer to https://deb.kamailio.org/ for getting the repo based on your distro

### Step 2: Add Kamailio Repo
``` 
wget -O- https://deb.kamailio.org/kamailiodebkey.gpg | sudo apt-key add -
vim /etc/apt/sources.list
```
```
deb     http://deb.kamailio.org/kamailio57 bookworm main
deb-src http://deb.kamailio.org/kamailio57 bookworm main
```
### Step 3: Kamailio Installation

```
apt update
apt -y install kamailio
```

Check Kamailio Module:
To check all kamailio Module use this command
```
apt search kamailio
```
For example to install kamailio websocket:
```
apt install kamailio-websocket-modules
```

### Step 4: Starting the service
```shell
systemctl kamailio start
```

***
## On Rocky Linux 9 from source code 

-  [Rocky Linux 9 on DigitalOcean](https://m.do.co/c/fbdbc4af4eaf) 
-  Latest stable Kamailio version 

### Step 1: Update and Install Prerequisites
```shell
dnf install git flex bison make autoconf  openssl-devel libxml2-devel pcre-devel gcc gcc-c++
```
### Step 2: Download source code from github
```shell
cd /usr/local/src/
git clone https://github.com/kamailio/kamailio.git
```
### Step 3: Compile the code and install 
```shell
make all 
make install
make config
```
### Step 4: Starting Kamailio Services
```
kamailio
```
 