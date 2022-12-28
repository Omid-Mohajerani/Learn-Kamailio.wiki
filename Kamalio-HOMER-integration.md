## Install Homer 

[https://github.com/sipcapture/homer/wiki/Quick-Install](https://github.com/sipcapture/homer/wiki/Quick-Install)

## Kamalio Configuration 

Define HOMER Variable  
```
#!define WITH_HOMER
```
 
Load HOMER module

```
#!ifdef WITH_HOMER
loadmodule "siptrace.so"
#!endif

```
define parameters

```
#!ifdef WITH_HOMER
modparam("siptrace", "duplicate_uri", "sip:95.179.251.147:9060")
modparam("siptrace", "hep_version", 3)
modparam("siptrace", "hep_mode_on", 1)
modparam("siptrace", "hep_capture_id", 1)
modparam("siptrace", "trace_to_database", 0)
modparam("siptrace", "trace_on", 1)
modparam("siptrace", "trace_mode", 1)
modparam("siptrace", "trace_sl_acks", 1)
#!endif
```

restart kamailio
```
killall kamailio
kamailio
```
On HOMER Server allow ports

for web
```
iptables -I INPUT -p tcp --dport 9080 -j ACCEPT
```

for Hep (Just give access to Kamailio Server) 
```
iptables -I INPUT -p tcp -s 95.179.251.147 --dport 9060 -j ACCEPT
```