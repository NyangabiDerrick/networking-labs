# Lab2: Basic LAN with a switch and Three PCs

## Objective
Build a small LAN in GNS3, assing static IPs, verify connectivity, and observe ARP and ICMP traffic.
 
## Tools
- Ubuntu [Ubuntu 26.04.1 LTS]
- GNS3 [3.0.6]
- VPCS (Vitual PCs), GNS3 Ethernet Switch
- Wireshark

## Topology
![Topology](screenshots/topology.png)

## Addressing Table
| Device | Interface | IP Address | Subnet Mask|
|--------|-----------|------------|------------|
| PC1 | e0 | 192.168.10.1 | 255.255.255.0 |
| PC2 | e0 | 192.168.10.2 | 255.255.255.0 |
| PC3 | e0 | 192.168.10.3 | 255.255.255.0 |

## Steps
1. Created a new GNS3 project named Lab2.
2. Added 3 VPCS nodes and 1 Ethernet switch.
3. Connected PC1, PC2 and PC3 to switch ports e0, e1 and e2.
4. Started all devices.
5. Configured each PC with 'ip <address>/24' and saved with 'save'.
6. Tested connectivity with 'ping'.
7. Captured traffic on the PC1-Switch link with Wireshark.

## Verification
![PC1 config](screenshots/PC1-Config.png)
![Ping Success](screenshots/Ping-Success.png)
![ARP table](screenshots/showarp&failedping-wrongsubnet.png)

## Packet Capture
![Wireshark](screenshots/wireshark-PC1toSwitch.png)

[When PC1 pinged PC2, it first needed PC2's MAC address, so it sent an **ARP request** as a broadcast asking "Who has 192.168.10.2?". The switch flooded this broadcast out of all its ports, and only PC2 answered with an **ARP reply** giving its MAC address. The switch also learned which port each MAC address was on. With the MAC known, PC1 sent an **ICMP echo request** (the ping) directly to PC2, and PC2 returned an **ICMP echo reply**, confirming connectivity between the two devices.]

## Experiment: Wrong Subnet
I changed PC3 to 192.168.20.3/24. The ping from PC1 failed because they were on different networks and there was no router.

![Failed ping](screenshots/showarp&failedping-wrongsubnet.png)

## What I Learned
- [How a switch learns MAC addresses]
- [Why ARP is needed]
- [What a subnet mask does]
- [Why different networks need a router]

## Project File
The exported GNS3 project is ['Lab2.gns3project'](Lab2.gns3project)
