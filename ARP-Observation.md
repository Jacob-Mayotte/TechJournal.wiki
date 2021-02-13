In this lab I observed how ARP operates and how the different layers of the OSI Model incorporate with ARP.

Commands: 
ipconfig /all: Provides default gateway and other information 

netsh interface ip delete arpcache: Deletes any saved ARP results in caches

ping: request that is used to test network ability of other devices on network

Answers to lab questions: 
To open an admin command prompt I can type cmd in the windows search bar. From there I can navigate to run at administrator. 

To clear the arp cache the command  netsh interface ip delete arpcache, must be used inside the admin command prompt. 

To filter for ARP packets I can use the filter bar in wireshark and type 'arp'. 

A issue that I ran into was interpreting the difference in the packets. To understand this though I read the info section of the packets in Wireshark. 
