[completed Lab] (https://drive.google.com/file/d/1hxcC1ZlJ3zHEi_nqEdihgjsgcAWTyRJi/view?usp=sharing)

To configure a Wireless LAN, first a wireless router must be enabled, and configured

to do this, you must first understand how many devices you expect to be connected, and what your use case would be for the router itself

Some examples:

A cafe with a lot of in and out traffic, you would want the DHCP leases to expire about as often as customers leave, so you would set them to 20 minutes

An office setting would require clients and employees to have their devices connected to access points almost all day, so a DHCP lease of 8 hours would be best

the lease times and IP ranges all depend on what you need for your exact setting, so make sure to plan them accordingly

## Now to actually configure the router

This is the GUI for cisco packet tracers Wireless router

![{44BBBC78-A009-48C7-9F59-4FD4F7BF980F}](https://github.com/user-attachments/assets/fff9a294-fa80-4acd-889d-6fb138a7b820)


I am using an IP range of 192.168.1.100 - 192.168.1.149

so 50 hosts total,

to do this you would input how many users you want, along with your starting IP address

![{56E29214-162B-4905-882F-14756277EA9E}](https://github.com/user-attachments/assets/cce6ae6d-187a-4a0a-9f54-30a71c7d8960)

and make sure to enter the Default gateway for your internet access (and DNS server address if you have any locally hosted services)

![{BAAF3544-B11A-455D-98A3-E5E0343F8BF1}](https://github.com/user-attachments/assets/e1407333-f71a-4d30-867b-3d17d7f90d96)

then set the SSID and password in the wireless > wireless security tab

![{7589C66C-592C-4283-83DC-FAF44D3BDE6A}](https://github.com/user-attachments/assets/8a581e15-9399-4373-8945-021db1ce850d)

once that is complete and you have the correct info for your wireless router, connect to the network on your endpoint device

![{71B9C284-E9E9-4A02-890E-6FD250B67737}](https://github.com/user-attachments/assets/701a3b0f-e60b-44df-b240-b80d1a3f7289)


I had trouble connecting to the webserver that i had on 192.168.30.15 but i didnt input the IP address into the search field, putting the proper IP, then putting /image.html after resulted in being able to view the webserver from the laptop

![{92FB6E8F-610F-41F4-8CA9-A3B60B60AE3C}](https://github.com/user-attachments/assets/4536b27d-89eb-483e-bae5-dbeb33550cda)
