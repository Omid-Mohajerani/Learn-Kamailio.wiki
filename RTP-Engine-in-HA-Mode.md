The "subscribe-keyspace" command allows the RTP engine to subscribe to keyspace notifications from a Redis database. Once the RTP engine is subscribed to a keyspace notification, it will receive notifications whenever certain events occur within the database, such as the insertion or deletion of a key.

The RTP engine can use keyspace notifications to keep track of various types of data that are stored in the Redis database, such as session information or media stream data. By subscribing to keyspace notifications, the RTP engine can stay informed about changes to the data in the Redis database and take appropriate action as needed.

It's worth noting that the "subscribe-keyspace" command is specific to Redis and is not part of the core functionality of the RTP engine. Instead, it is an optional feature that can be used in conjunction with the RTP engine to enable additional functionality or integration with other systems.


***
view sessions 

./rtpengine-ctl list sessions all