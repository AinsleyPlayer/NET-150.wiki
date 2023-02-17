In this lab we setup a default gateway to ping across other networks, configured and observed them.

**How do you set the gateway address on a workstation in Packet Tracer?**

Because we know how to set up IP addresses, we start off by doing that, to define the gateway you want to click on PC, go to the Config tab, go to settings, and loom at the Gateway bar, for this lab Ginter gave us these to use-
![image](https://user-images.githubusercontent.com/90421152/219730431-71fee4a4-acca-44cf-8967-6205eae528c8.png)

Enter in the gateway IPs for each PC, and you're all set.

**How do you set the IP and subnet mask on different interfaces of a multilayer switch?**

You want to click on the multilayer switch, click on the Config tab, go to FastEthernet0/1(or whichever interface), and go to the IP Configuration bar, to which Ginter gave us these-
![image](https://user-images.githubusercontent.com/90421152/219734175-ad8d2d15-b69b-41b9-a6c9-452d28acdc04.png)

Because each port is different, you need to use a different address for each.

**How do you enter simulation mode in Packet Tracer?**

On the bottom right hand corner, there is a button that says Simulation, click it, you should see a panel - click the Show all/None button, click the Edit Filters button and check for the ICMP bar in the IPv4 tab that appears, ping PC1 from PC0, the ping should appear in the simulation window, click the arrow/play (>|) button until the packet(s) get to PC1.

**How do you set which types of packets you want to see in Simulation Mode?**

Clicking on the packet at the multilayer switch, you'll see a summary of the OSI info that the packet contains as it both comes to and leaves the switch, at layer 2 you'll see something similar to 'AAAA.AAAA.AAAA >> BBBB.BBBB.BBBB' - this means that the packet is being sent from the MAC address AAAA.AAAA.AAAA to the MAC address BBBB.BBBB.BBBB. If you click on the Inbound and Outbound info tabs, you can see how this data is specifically formatted within each packet.