## On Server Step 1:

```
sudo apt update && sudo apt install wireguard
cd /etc/wiregaurd/
wg genkey | tee /etc/wireguard/privatekey | wg pubkey > /etc/wireguard/publickey
vim /etc/wireguard/wg0.conf
```

```
[Interface]
Address = 10.200.200.1/24
SaveConfig = true
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT;iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE;
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT;iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE;
ListenPort = 51820
PrivateKey = +B7ohNzRPcrJSCBioC1wQZNs10XmA26QZqtRhQcVnGE=
```

```
vim /etc/sysctl.conf
```
enable net.ipv4.ip_forward=1
```
sysctl -p
```
up the interface 
```
wg-quick up wg0
```


## On Client
```
sudo apt update && sudo apt install wireguard
cd /etc/wiregaurd/
wg genkey | tee /etc/wireguard/privatekey | wg pubkey > /etc/wireguard/publickey
vim /etc/wireguard/wg0-client.conf
```

```
[Interface]
PrivateKey=sDqCZdemUd1lF+xrYRPWPzPRN84DP0lsUUzzyxkXTEI=
Address = 10.200.200.2/32

[Peer]
# This is server public key that you need to use here
PublicKey=aib41OyjlMi6ztXuG/OuOtLRl56/YYD671icHi2z7AU=
Endpoint=209.38.232.150:51820
AllowedIPs=10.200.200.1/32
PersistentKeepalive=25
```

up the interface 
```
wg-quick up wg0-client
```

## On Server Step 2:
Use the public Key of the client. you can get it by running wg show on the client 

```
wg set wg0 peer zrvCVbuR7LpPZnq253+0froMajstVS/PmdXzJ1fKeC8= allowed-ips 10.200.200.2/32
```

