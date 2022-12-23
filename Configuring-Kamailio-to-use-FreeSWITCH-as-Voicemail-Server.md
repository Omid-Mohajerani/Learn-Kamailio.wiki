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

${FreeswitchConfDirectory}/directory/default/MyKamailio.xml

```XML
  <include>
     <user id="mykamailio" cidr="95.179.251.147/32">
       <params>
         <!--<param name="password" value="$${default_password}"/>-->
       </params>
       <variables>
         <variable name="toll_allow" value="domestic,international,local"/>
         <variable name="accountcode" value="mykamailio"/>
         <variable name="user_context" value="MyKamailio-Inbound"/>
      </variables>
    </user>
  </include>
```


