In this lab I observed different packets to view different MAC addresses in LANS. 

Commands: 

Ping: This sends a request over said network to test if a device is connected. 

Start/Stop on wireshark: Enables the ability to actually view packets and have the program stop receiving them for a period of time. 

Wireshark Display Filter: Was helpful to find a specific packet in this case it was helpful to find ICMP.

Answers to lab questions:

I found my ethernet interface by looking at the graphs that wireshark creates visually for the user. This was found on start up on wireshark. 

I used the ICMP filter, which enabled me to see the ping request I had sent from my system. 

I found the MAC addresses within the network packets ethernet II section on wireshark. 

One of the issues that I had run into were how to find my own MAC address. I then asked Professor Reeves and he provided instruction to resort to the ipconfig /all. This provided me my subnet id. This then led to the findings of my MAC address. 

