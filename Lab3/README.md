# Lab3: Connecting different networks using a Router

## Objective
Connect two separate networks and make PC1 reach PC3, which failed in Lab2 because there was no router.

## Tools
- Ubuntu [Ubuntu 26.04.1 LTS]
- GNS3 [3.0.6] 
- VPCS (Virtual PCs), GNS3 Ethernet Switch, FRRouting Router (Docker)
- Wireshark

## Topology
![Topology](screenshots/topology.png)

## Addressing Table
| Device | Interface | IP Address | Subnet Mask |
|--------|-----------|------------|-------------|
| PC1 | e0 | 192.168.10.1 | 255.255.255.0 |
| PC2 | e0 | 192.168.10.2 | 255.255.255.0 |
| PC3 | e0 | 192.168.20.1 | 255.255.255.0 |
| PC4 | e0 | 192.168.20.2 | 255.255.255.0 |

## Steps
1. Created a new GNS3 project named Lab3.
2. Added 4 VPCS, 2 Ethernet Switches and 1 Router.
3. Connected PC1, PC2 to Switch1 then PC3, PC4 to Switch2.
4. Connected Switch1 and Switch2 to R1.
5. Started all devices.
6. Configured R1 with addresses 192.168.10.254/24 for eth0 and 192.168.20.254/24 for eth1, and for both interfaces 'no shutdown'.
7. Configured each PC with 'ip <address>/24' and saved with 'save'.
8. Tested connectivity with 'ping'.
9. Captured traffic on the Switch1-R1 link with Wireshark.

## Verification
### Configuration of the PCs
![PC1 Config](screenshots/PC1-Config.png)
![PC2 Config](screenshots/PC2-Config.png)
![PC3 Config](screenshots/PC3-Config.png)
![Pc3 Config](screenshots/PC4-Config.png)
### R1 Configuration
![R1 Interfaces](screenshots/R1-interfaces.png)
![R1 Routing Table](screenshots/R1-routing-table.png)
### Ping Success
![Ping Success](screenshots/ping-success.png)
### Traceroute
![Traceroute](screenshots/Traceroute.png)

## Packet Capture
![Wireshark](screenshots/wireshark-Switch1-to-R1.png)
When PC1 pinged PC3, it first notices that 192.168.20.1 is on a different network, so it did not ARP for PC3. Instead, it sent an ARP request as a broadcast asking "Who has 192.168.10.254?", which is its default gateway (R1). R1 answered with an ARP reply giving the MAC address of its eth0 interface. PC1 then sent the ICMP echo request to R1's MAC address, while the destination IP address stayed as PC3's. R1 looked up 192.168,20.0/24 in its routing table, forwarded the packet out of eth1 (using its own ARP to find PC3's MAC), and PC3 returned an ICMP echo reply back through R1 to PC1. This showed that the IP addresses stay the same from end to end, while the MAC addresses change at each hop.

## Experiment: No Router
I stopped R1, the router connecting the two networks. When PC1 (192.168.10.1) pinged PC3 (192.168.20.1), the ping failed because PC1 had no working gateway to forward traffic to another network. This shows that a router is required for devices on different networks to communicate. 

![Failed Ping](screenshots/failed-ping.png)

## What I Learned
- A router connects different networks, which a switch alone cannot do.
- A default gateway is the router address a PC sends traffic to when the destination is outside its network.
- A PC decides whether a destination is local or remote by comparing it against its own subnet mask.
- For remote destinations, the PC ARPs for the gateway, not for the final destination. 
- R1 learns connected routes automatically once its interfaces have IP addresses and are up.
- The router forwards packets between interfaces (eth0 and eth1) by matching the destination IP to a network in its routing table.
- IP addresses stay the same end to end, while MAC addresses change at each hop.
- Without a gateway, or with the router stopped, devices cannot reach other networks.
- A switch works within one network, while a router works between networks.
- FRRouting commands (configure terminal, interface, ip address, show ip route) are very similar to Cisco IOS, so the skills carry over.
- Docker containers can act as routers in GNS3, and vtysh is the shell for configuring FRR.

## Project File
The exported GNS3 project is [Lab3](Lab3.gns3project)
