a LAN allows connections of devices on the same local network

devices on a LAN can communicate "NIC to NIC"
in a LAN, NIC's will only pay attention to packets with it's own MAC address as the destination address

LAN's have evolved from using a linear bus to a "star" bus where hubs are used

Hubs are "dumb" layer 1 devices, they do not inspect packet addresses, they just send all packets out of all ports, 
each devices NIC will accept or discard based on the MAC

hubs examine only the bits of a packet, whatever it receives is forwarded through all interfaces
full duplex interface (whatever comes in one interface is forwarded out all other interfaces)
half duplex interface (only one device can send to prevent collisions)

most modern LAN's use a "switched star" topology
in these networks, switches connect devices

Switches are a layer 2 device, and they inspect packets for mac addresses and knows the mac addresses of the ports, unlike hubs

switches store the mac addresses and port info in a table, known as a "cam" or "mac" table

Switches build these tables by acting as a hub and seeing which Addresses correspond to each port
when a switch doesnt know a MAC address, it broadcasts the packet out of all ports to determine which port/device the packet is meant for.

Ethernet switches examine ethernet frames

full duplex interfaces can both send and receive at the same time (no collisions)

ARP -- address resolution protocol

arp protocol will send a broadcast to all F's in the MAC address, asking who is using (ip address)
then said computer will respond with their mac address

![image](https://github.com/user-attachments/assets/80d54660-f7cd-4086-ab92-7b13ce33e1c9)

ARP basically asks every device on a LAN, who is using which mac address,
An OS would save to an ARP cache to store the MAC address of recently resolved IP addresses

The systems sends an ARP request to the Default Gateway
• The Layer 2 Header (Source and Destination MAC) are always
addressed for direct NIC-to-NIC communication
• So even if the packet is intended for Google, the destination
MAC will always be the next NIC
• As a packet crosses networks - the Layer 3 Header (IP) stays
the same but
• The Layer 2 Header (MAC) is re-written as it crosses each
router

even though the packet needs to be routed through many different networks, the IP address stays the same

when networks get too large, ARP broadcasts can hog alot of network traffic, which is one of the reasons why we segment networks