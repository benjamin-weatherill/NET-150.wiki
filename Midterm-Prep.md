
- 4 common LAN Topologies
  - Star
    - Connected to a central router
  - Ring
    - Chained together
  - Mesh
    - All computers connected directly to all other computers
  - Bus
    - All computers connections split off from one central cable
<img src="https://user-images.githubusercontent.com/36055231/219236519-03c3308f-436e-4d8d-a455-2e88d1cea8b4.png" width="600" />

- Physical Address (aka MAC Address)
  - An address that is provided by the network card, assigned by the manufacturer
  - Linked with a IP address in a network 
  - In the Data Link layer of OSI Model
  - Format: xx:xx:xx:xx:xx:xx
- Command to view IP configuration in Windows
  - `ipconfig /all`
- OSI Model layers
<img src="https://user-images.githubusercontent.com/36055231/219235105-e0468670-ff0a-4b25-809b-707d4107b043.png" width="200" />

- Role of a "router"
  - A router assigns IP addresses(using DHCP) and is the mid point between a computer and the internet. 
  - A gateway of a local network
- Network Hub
  - Similar to a switch
  - Used to pass data to multiple ethernet cables within a network
  - Works on the Physical layer(layer 1) of the OSI model
- Network Switch
  - Similar to a hub
  - Used to pass data to multiple computers via ethernet cables
  - Works on the Data Link layer(layer 2) of the OSI model
- Broadcast Domain
  - A logically separated computer network
  - A network where there is a reachability among nodes using the Data Link layer
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20220518112335/BRAODCAST1.jpg" width="500" />

- Default Gateway
  - In most networks, the default gateway is the router. 
  - An intermediary device between the LAN and the internet
  - Usually has an IP ending in 1
    - Typical IP `192.168.1.1`
- Purpose and function of ARP
  - The Address Resolution Protocal(ARP) is used to connect IP addresses to MAC addresses
  - It translates between MAC and IP addresses
  - Works on the Network layer(layer 3) of the OSI model
- IPv4 Addresses
  - IP addresses are used to identify a computer on a LAN
  - Stored on the Network layer(layer 3) of the OSI model
  - Format: xxx.xxx.xxx.xxx
- Role of subnet mask
  - The subnet mask is used to determine what portion of the IP address is used for the network identifier and the host
  - Allows a network to be divided into smaller subnetworks
- Simple subnetting
<img src="https://user-images.githubusercontent.com/36055231/222986344-e983f694-b42f-433a-a7cf-b4bae8724cd4.png" width="600" />

  - Selecting the correct subnet mask
    - The subnet mask is a 32-bit value
    - The subnet mask depends on the number of hosts, the available address space, and the network topology
    - You must select one that provides enough addresses for the hosts on the network, while minimizing waste but also allowing for growth
  - Identifying the Network Address (all 0's in Host ID)
    - You must perform a bitwise AND operation on the IP address and subnet mask
  - Identifying the Broadcast Address (all 1's in the Host ID)
    - You must perform a bitwise OR operation on the IP address and subnet mask
  - Identifying useable host ranges in a subnet
    - The useable host range is all IP address between the network address and broadcast address excluding those two addresses
- Reserved "private" IP addresses
  - The 10/8 IP range is private
  - The 172.16/12 IP range is private
  - The 192.168/16 IP range is private
- Using ping to test connectivity
  - The `ping` command can be used to ping any computer using ICMP packets
  - For example: using `ping google.com` is a reliable host to ping as it us almost always running. If you get a response you have internet connectivity
- Parsing a Wireshark Capture to find the MAC Addresses and IP Addresses in a Packet
  - Wireshark is a packet capture program
<img src="https://unit42.paloaltonetworks.com/wp-content/uploads/2020/03/Figure-4-Correlating-the-MAC-address-with-the-IP-address-from-any-frame.-900x530.png" width="500" />

- Building a simple LAN in Packet Tracer
  - Adding a router, switch, and a couple PCs
  - Connect them all together
  - Assign IP addresses and a subnet mask to all the PCs and router

<img src="https://itexamanswers.net/wp-content/uploads/2017/03/2017-04-05_215551.png" width="600" height="450" />




