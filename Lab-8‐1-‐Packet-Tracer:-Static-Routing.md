Tech Journal Entry:
Create entry for configuring static routes so that you can use it as a reference for future labs.

In order to create static routes, you first need to figure out which pc's/switches are connected in the same router, if they are in the same network and which of its interfaces to send out of. 

1. Click on the pc, go into config then hover over to CLI, type "enable" and afterwards "config terminal"
2. When writing out the line command to config, start off with #ip route (network address, subnet mask, interface to send out of). 
3. When your done type "exist" to leave config mode
4. Type "show ip route" - This will show the ip route you've configured and where they are connected.
