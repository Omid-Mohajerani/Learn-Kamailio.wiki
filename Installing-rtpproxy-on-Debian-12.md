'''console
apt install build-essential git
cd /usr/src/
git clone -b master https://github.com/sippy/rtpproxy.git
git -C rtpproxy submodule update --init --recursive
cd rtpproxy
./configure
make
make install
```
run rtp proxy
```console
rtpproxy -F -s udp:localhost:7722 -l  192.168.0.100
```
verify if it is running
```console
netstat -na | grep 7722
netstat -na | grep 7722
```

