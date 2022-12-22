Add to the beginning of the file:
```
#!define WITH_NAT
#!define WITH_RTPENGINE
```
Change RTPEngine Port Parameter

```
modparam("rtpengine", "rtpengine_sock", "udp:127.0.0.1:2223")

```
```
route[RELAY]{
   ...
   if (has_body("application/sdp")) {
       rtpengine_manage();
   }
   ...
}
```
```
onreply_route[MANAGE_REPLY] {
        xdbg("incoming reply\n");
        if(status=~"[12][0-9][0-9]") {
                route(NATMANAGE);
        }
        if (has_body("application/sdp")) {
                rtpengine_manage();
        }

}
```




