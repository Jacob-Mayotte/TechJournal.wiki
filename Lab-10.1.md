For this lab we observed a given packet tracer file to understand how to configure and troubleshoot RIP version 2.

Issues: At first I tried to repeat step 2 for Router one and router three. This was incorrect because I had just used the same addresses that I had used for router 2. I noticed that I had to use the correct addresses for the different routers. 

Learned/Answers to questions:
 To enable RIPv2 I have to go to the router, then the CLI tab. There I get to the base layer of the command interface, and type 'router rip,' then specify 'version 2.' Then use 'network' followed by the addresses that are appropriate for said router. 
The router should advertise the network it represents, and the network it wants to communicate with. To view the PDU details I should toggle to 'simulation mode.' Then go to the event window, and click 'show all/none.' Then click edit filters and select RIP. To see the details of the packets being displayed I should click the colored box that is under RIP protocol. Then click the PDU details tab. 