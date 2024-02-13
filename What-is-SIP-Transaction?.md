SIP Transaction Definition in [SIP RFC 3261](https://www.ietf.org/rfc/rfc3261.txt)


![](https://github.com/Omid-Mohajerani/Learn-Kamailio/blob/main/screenshots/RFC3261_SIPTransaction.png?raw=true)

![](https://github.com/Omid-Mohajerani/Learn-Kamailio/blob/main/screenshots/RFC3261_SIPTransaction_2.png?raw=true)


What I understand: 

* SIP transaction consists of a single request and any responses to that request.
* In case the request was an INVITE, the transaction also includes the ACK if the final response is not a 2xx response.

So how many SIP transactions do we have here? 
![](https://github.com/Omid-Mohajerani/Learn-Kamailio/blob/main/screenshots/siptransaction_invite_withoutAuthentication.png?raw=true)
