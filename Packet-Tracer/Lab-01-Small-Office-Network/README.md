CCNA Practical Lab 01 – Small Office Network

Objective

Build and configure a basic small office network using Cisco Packet Tracer.

The aim was to connect multiple end devices through a switch and router, configure IPv4 addressing and verify network connectivity.

Network Topology

* 1 × Cisco 2911 Router
* 1 × Cisco 2960 Switch
* 3 × PCs
* 1 × Server

IP Addressing Scheme

Device	IP Address	Subnet Mask
Router	192.168.1.1	255.255.255.0
PC1	192.168.1.10	255.255.255.0
PC2	192.168.1.11	255.255.255.0
PC3	192.168.1.12	255.255.255.0
Server	192.168.1.20	255.255.255.0

Default gateway for all end devices: 192.168.1.1

Router Configuration

enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown

Testing and Verification

Used the ping command from PC1 to test connectivity with:

* PC2 – 192.168.1.11
* PC3 – 192.168.1.12
* Server – 192.168.1.20

All ping tests completed successfully with 0% packet loss.

Skills Practised

* Basic network topology design
* Ethernet cabling
* IPv4 addressing
* Subnet masks
* Default gateways
* Router interface configuration
* Cisco IOS CLI
* Connectivity testing using ICMP ping

What I Learned

I learned how to build a basic LAN, configure a router interface and assign IP addresses to network devices.

I also learned how to use ping to verify connectivity and troubleshoot basic network communication.

Future Improvements

* Configure DHCP on the router.
* Explore VLANs and switch configuration.
* Create additional subnets.
* Practise routing between different networks.

Status: Completed
