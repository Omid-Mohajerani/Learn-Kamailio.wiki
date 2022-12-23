## Kamailio Configuration:

Enable Voicemail Module by adding with_voicemial at the beginning of kamailio.cfg file.

```
#!define WITH_VOICEMAIL
```

define you FreeSWITCH as voicemail server by setting: 

```
voicemail.srv_ip = "" desc "VoiceMail IP Address"
voicemail.srv_port = "5060" desc "VoiceMail Port"
```
## FreeSWITCH Configuration:



