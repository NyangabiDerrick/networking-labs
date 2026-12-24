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
### Packet Capture
![Wireshark](screenshots/wireshark-Switch1-to-R1.png)

