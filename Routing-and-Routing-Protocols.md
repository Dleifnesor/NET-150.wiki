Routers are devices that transfer packets between different
networks
IP network uses the Net ID portion of the IP address to identify the specific network

Routers inspect the Layer 3 header of packets --
Makes decisions based on the IP network address information in the packet

Switching is layer 2,
it looks at the layer 2 headers and monitor the MAC addresses

Routing is layer 3,
they build tables of network ids and the IP of the next router in the direction of the next network
Inspects packets for NetID of IP address and forwards to next router on the way

At a minimum, router tables need to have the network address, the Subnet mask, the Next hop (neighboring router), and the interface (which routers in the network can forward the packet to the next hop)

![{D6067D1A-DE20-4544-82BF-B466BF5248A7}](https://github.com/user-attachments/assets/1d4f0fe7-9e1e-4ace-94f4-f72692c335ff)

Default route (gateway of last resort)
Routers can also add a “Default Route” to their table
This route will be used by default if the destination network is not in the table
This is used in orgs where the network routers only needs to know the internal Champlain network addresses (all other network can be sent to the ISP)

HOW ROUTING TABLES ARE MADE

Can be manually entered by a network admin, or automatically added with direct connection
manually entered tables are known as static tables
dynamic tables use protocols so that the router can send routing table information to their neighbors