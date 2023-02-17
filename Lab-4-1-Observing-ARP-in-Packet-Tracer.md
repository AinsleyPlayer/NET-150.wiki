For this lab we used Packet Tracer to look at a created network's MAC addresses, and how to change/enter in IP addresses, then ping other computers on the network, and look at the Switch's MAC address table

**How do you check for a MAC address on a Packet Tracer PC?**

You can simply hover over the PC to check, or you can go over to Config, scroll down and click on FastEthernet0 and look for the MAC Address bar.

**How do you change an IP address on the PC?**

The PCs don't have an IP address by default so you will have to enter one, for this lab, Prof.Ginter gave us a table-
![image](https://user-images.githubusercontent.com/90421152/219721983-3a4638e0-cd60-4361-8365-0afb45da8d68.png)

Change your IP Configuration from DHCP to Static so you can change it, then enter in your IP Address and Subnet Mask.

**How to ping other computers on the network?**

After having done the previous two things, attack the PCs to the switch with the straight black cables, go into the Desktop tab, go to Command Prompt, and enter in 'ping' followed by another PC's IP address

**How to check MAC address table?**

For this, you want to make sure each PC has been pinged - or they all won't show up, go to the CLI tab of the Switch, if you get a prompt saying **Switch>** then type enable to access the admin mode, and if you see **Switch(config)#** type in 'exit' - we want to see the prompt **Switch#**, then enter in 'show mac-address-table' to see the table
