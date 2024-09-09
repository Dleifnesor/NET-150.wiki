In this lab we observed packets sent and received through a program called Wireshark, 

Commands used:

ping

ipconfig/all

arp -a (not told to use but is useful in finding MAC addresses)

Problems found:
I was unable to ping the default gateway, however, I was able to ping it when I connected my laptop through ethernet









ipconfig/all arp-a [ip address]

Default gateway: 184.171.144.250

MAC address of my own machine:  70-66-55-BF-F3-C7

Mac address of the Default gateway router: 00-00-5e-00-01-64
![image](https://github.com/user-attachments/assets/c824591e-9a53-409f-a554-501b2d7a47d9)


![image](https://github.com/user-attachments/assets/c4b0b61e-e586-4dc9-b67a-d0d5213a51dd)

to view the destination MAC address of a packet, first go to the Ethernet II drop down on the bottom left, then click the dropdown menu for the destination, it will be under "Source"

![image](https://github.com/user-attachments/assets/f934366e-f9d8-471b-8eb1-334a220a7e43)

For this ICMP packet, the source is AzurewaveTec_bf:f3:c7 or (70:66:55:bf:f3:c7)
the destination is IETF-VRRP-VRID_64 or (00:00:5e:00:01:64)

![Screenshot 2024-09-06 151659](https://github.com/user-attachments/assets/7d62515f-3f4f-4c9d-91cf-30e2baa75f20)

ping www.timeslive.co.za

the request packet:
![image](https://github.com/user-attachments/assets/d21d97b1-629e-40c0-ba01-95d90da50a67)

the reply packet:
![image](https://github.com/user-attachments/assets/f50996f4-6cf1-46b5-b1e5-3a095b07b28a)


