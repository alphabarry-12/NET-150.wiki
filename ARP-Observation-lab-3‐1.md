A brief (one sentence) summary describing what you did in the lab.

In this lab, I observed how an ARP operation works by first pinging my gateway, then my partner and google DNS server. 

Any commands or instructions that you found useful and will need to use again in the future.

Commands: arp -d, netsh, arp -a

Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.

A problem I face during this lab, is trying to figure out how to draw a representation of an ARP request and response from my neighbor. I looked at the slides and google to figure it out. 

In order to dump an ARP Cache on Linux is first by starting a capture and pinging an IP address. Once you're done pinging, stop the capture and filter in Wireshark ARP. From there, you'll see a dump of ARP cache's. 