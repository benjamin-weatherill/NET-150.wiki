I requested a ping from my default gateway and from [https://www.timeslive.co.za/](https://www.timeslive.co.za/). I captured these packets with Wireshark and analyzed the MAC addresses of the source and destinations.

Questions:
- What is a MAC address and what are its components?
  - A MAC address is a unique identifier assigned to network interfaces that is used to identify devices on a network and to communicate on the physical network segment. It is represented as a string of hexadecimal digits and is made up of an organizational unique identifier (OUI) assigned by the IEEE, and a unique device identifier assigned by the manufacturer. It is used in the Address Resolution Protocol (ARP) to translate network addresses to physical addresses.
- How to get a MAC address.
  - The MAC address is provided by the physical network card.
- What is Wireshark and how to use it. 
  - Wireshark is a packet capture program
- How to find a protocol in Whireshark.

To find a specific protocol in Wireshark, you can use the filter bar located at the top of the Wireshark window.
1. Start by opening Wireshark and capturing some network traffic.
2. Next, type the name of the protocol you want to find in the filter bar. For example, if you want to find all HTTP traffic, you would type "http" in the filter bar.
3. Press enter, and Wireshark will display only the packets that match the filter.

You can also use the filter bar to filter on other criteria, such as IP addresses, ports, or specific flags. You can also use advanced filters to filter on multiple criteria at once.

Another way to find a protocol is by using the "Protocol" column in the packet list. It will show you the protocol of the packet in that row. You can then use the filter bar to filter on that protocol.
