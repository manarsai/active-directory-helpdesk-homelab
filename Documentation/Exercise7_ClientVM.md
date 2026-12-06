## Exercise 7: Create a Windows 11 Pro Client VM (CLIENT01), Join Client to Active Directory Domain

In an actual company, employees use their own computers to sign in to the company system. I'm going to simulate this by creating a separate virtual machine called CLIENT01. This will act as Sarah's work computer. 

For the Windows Client workstation, I downloaded the Windows 11 installation ISO and downloaded Windows 11 Pro.

When I set up the CLIENT01 virtual machine, I configured two network adapters:
<br>
Adapter 1: NAT, to provide internet access.<br>
Adapter 2: Internal Network (NORTHSTAR), to allow communication with the private lab network.

I then configured the NORTHSTAR network adapter with the following static settings:<br><br>
IP address: 192.168.10.20<br>
Subnet mask: 255.255.255.0<br>
Preferred DNS server: 192.168.10.10 (DC01)

I tested network connectivity between CLIENT01 and the Domain Controller using the ping command.

<img width="702" height="347" alt="image" src="https://github.com/user-attachments/assets/7e799df5-2fae-41e5-8ca3-a3fc6eeaf3d2" />

<img width="676" height="327" alt="image" src="https://github.com/user-attachments/assets/6269971a-c62b-4c74-9514-faa4db6e75ec" />

<img width="600" height="345" alt="image" src="https://github.com/user-attachments/assets/51c3b460-5d8b-4b09-8c57-4b7e2492bf9e" />

