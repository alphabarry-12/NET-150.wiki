In this lab assignment, I had to observe LAN activity specifically MAC addresses using the kali and Wireshark. 
Commands I found useful: ip route show
Instruction I found useful: In Wireshark, filter "ICMP" to show the packet request and response. 

I was having trouble trying to differentiate who is sending the packet and who is receiving. But I learned how to clearly differentiate what is the destination and the source in both a request and response packet.

What is a MAC address and what are its components?

A MAC address is a physical identifier built into a network interface controller (NIC) which assigns a unique serial number to a each specific hardware. Another component is Organizationally Unique Identifier (OUI). 

How to get a MAC address.

Simply by write out ip addr

What is Wireshark and how to use it. 

Wireshark is a tool use to capture and analyze network traffic. Once you're in Wireshark double click eth0 to see the network traffics.

How to find a protocol in Whireshark.

In apply a display filter, type ICMP. 