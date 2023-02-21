In this lab we look at routers, their configurations for IPs and use a sniffer.

**Configure the IPs on the router interfaces. **

So, putting in your IPs in the router (there were three ports) I used 192.168.1.1 - 192.168.3.1, for the PCs I had to use the router IPs to attach to the PCs, if the switch has the router interface of 192.168.1.1 - the PC has to look something like this 
![image](https://user-images.githubusercontent.com/90421152/220425893-66f42da3-5aab-4b56-a670-d8040b66a2b7.png)

Add this type of configuration to each PC and switch things around accordingly to each 

**Sniffer**

A sniffer looks at traffic like Wireshark does, to use it simply attack cables in between the hub/switch and the router, like a middle man.
![image](https://user-images.githubusercontent.com/90421152/220426638-f95b0b2e-67d5-4783-8ebf-04e0347c4bb8.png)


**Troubleshooting**
Attach hub/switch with a crossover cable instead of the straight through cable - straight through cable won't work.