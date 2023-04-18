In this lab, we use VLANs and simple configurations of routing between VLANs

**Creating VLANs on a switch**
Click on the switch, go to config/VLAN Database, and add the VLANs the switch will support, for this lab we did 
* VLAN num(10) Name(ENG)
* VLAN num(20) Name(MKT)
* VLAN num(30) Name(ACT)

**Config an interface as an Access port**
Go to FastEthernet0/1 and click to change the VLAN to 10(ENG), FastEthernet0/2 and change the VLAN to 20(MKT), and FastEthernet0/3 to VLAN 30(ACT)

**Config an interface as a Trunk port**
To configure the Trunk go to GigabitEthernet0/1 and click to change it from Access to Trunk, make sure VLANs 10,20, and 30(leaving defaults checked is okay), and repeat onto the other GigabitEthernets that connect to each other