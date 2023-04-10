# Introduction
By default, Kamailio employs the user portion of the SIP Address for authentication purposes or to locate the contact header.
This default  configuration restricts its functionality to a single domain,For example here  Alice @ CompanyA.omid.blog can register and call to Bob @ companyA.omid.blog  

![Kamailio MultiDomain Configuration ](https://github.com/Omid-Mohajerani/Learn-Kamailio/blob/main/screenshots/Kamailio_Multidomain_01.png?raw=true)

However, Kamailio's architecture is specifically designed to handle thousands  of calls per second.
Lets say I want to implement a multi-tenant environment, such as a hosted PBX or call center system and I want to service multiple customers with different domains. 

In the context of our example, I am looking to provide services to both Company A and Company B, that some employees may have the same names in both companies. For instance, Alice and Bob are present in both organisations. However, it's important to clarify that even though they share a name, they are distinct individuals with unique SIP usernames and passwords.

![](https://github.com/Omid-Mohajerani/Learn-Kamailio/blob/main/screenshots/Kamailio_Multidomain_02.png?raw=true)

# Kamailio multi domain configuration

Multi tenant functionality can be provided in 2 ways . Statically in config by using aliases .. Or a more dynamic way by using a domain module that can read domains from a database such as mysql or postgresql.

 

