## Classful Subnetting

In this lab we set up a network similar to Champlain's inside of Cisco Packet Tracer. We linked Joyce, Foster, and Skiff together. 
There were many struggles getting this network up and running. The IP configuration provided was confusing initially. 

### The Network:
![2023-03-02 10_39_53-Cisco Packet Tracer - done](https://user-images.githubusercontent.com/36055231/222478782-a8fec154-50c9-40b9-bff1-359a92f9bb13.png)

#### Serial Connections
The serial connections were difficult at first but in the end were very similar to other connections. We needed to add the serial module to the routers. We then were able to configure the IP information just like any other connection.

#### Definition of Classful Subnetting
Classful subnetting, unlike classless, uses fixed length subnet masks. Classless uses variable length subnet masks (VLSM). 

#### Routing Information Protocol (RIP)
RIP is a protocol used in computer networking to help devices figure out the best way to send data to each other. It does this by having routers share information with each other about which paths are available to send data and how much those paths cost. Routers use this information to decide which path to take to get data from one place to another. However, RIP is not very good for large or complicated networks, and newer protocols like OSPF and BGP are now used in those situations.


`Router(config)#` `router rip`

`Router(config-router)#` `version 2`

`Router(config-router)#` `network x.x.x.x`
