## Lab 2-1: Intro to Packet Tracer and Deploying/Pinging Devices
## Summary of the lab
**In this Lab we all downloaded Cisco Packet tracer we were locating, deploying and cable multiple types of these devices, we wanted to see if we are able to connect these devices and make sure one of the PC are able to ping the other.**
## Steps for the lab!
### Cabling devices
* First we were told to place down 2960 Switches(2x) once those were down we had to place down 6 PCs around it.
* After that we place Copper Straight-through cables from switch0 an switch1 to the 6 PCs and make sure we see the amber dots turn into green arrows.
* After we had to connect the switches with each other with Copper Cross-over cable, with also had an amber dot and around a minute later it was gone and it was a green arrow. 

***
<img width="688" height="388" alt="{EE6DAD23-A6CB-492B-9333-CD36642FA1CA}" src="https://github.com/user-attachments/assets/640c4762-dfd4-4db4-84e5-da2d12104c26" />

***

### Connectivity pinning/testing
* After we finish the first part we want to ping PC1 from PC0, So first we click on PC0 and then we go to FastEthernet0 to config and add in the IP Address and the subnet would automatically enter.
>IP Address: 192.168.3.100
>Subnet Mask: 255.255.255.0
* After we are going to ping PC1 by using the command (ping 192.168.3.200, and we will see if it works or not (this is what comes up)

***
<img width="429" height="272" alt="{5954DE63-FD01-4D67-A0A0-820EA4BFBA6F}" src="https://github.com/user-attachments/assets/7ad6c185-9c55-4b6c-b536-7ae98e84f72a" />

***

* I had no problem with it and it gave me the ping response right away.