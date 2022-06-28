Kamailio is honest enough to reply to the server name with Kamailio's name and version in reply. 

![Kamailio shows version and name in sip reply](https://github.com/Omid-Mohajerani/Learn-Kamailio/blob/main/screenshots/00_Kamailio_tips_hide_severname.png?raw=true)

to hide it we can use [topoh module in kamailio ](https://www.kamailio.org/docs/modules/devel/modules/topoh.html). 

This module hides the SIP routing headers that show topology details. It is not affected by the server being transaction stateless or stateful. The script interpreter gets the SIP messages decoded, so all existing functionality is preserved.

The module is transparent for the configuration writer. It only needs to be loaded (tune the parameters if needed). The SIP server can be restarted without affecting ongoing calls - once it is up, can encode/decode topology details, thus no call will be lost.

in order to hide the server name you need to 

1 - Load topoh module 
```
loadmodule "topoh.so"
```
2 - set server header 

```
server_header="Server: MS Lync";
```
3 - use modparam

```
modparam("topoh", "mask_key", "Omid key")
```
![Hide server name in SIP reply ](https://github.com/Omid-Mohajerani/Learn-Kamailio/blob/main/screenshots/01_Kamailio_tips_hide_severname.png?raw=true)