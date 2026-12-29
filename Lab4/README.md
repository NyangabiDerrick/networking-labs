# Lab4: VLANs, Trunks, Rapid Spanning Tree Protocol (RSTP) and Link Aggregation Control Protocol (LCAP) with Open vSwitch

## Objective
Build a switched network in GNS3 using three Open vSwitch switches. Create two VLANs, connect the switches with trunks, prevent a switching loop using with RSTP, and combine two cables into one logical link with LACP.

## Tools
- Ubuntu, GNS3, Docker
- Open vSwitch (gns3/openvswitch image)
- VPCS (Virtual PCs)
- Wireshark

## Topology
![Topology](screenshots/topology.png)

Three switches form a loop on purpose: SW1-SW2 (two cables, bonded), SW1-SW3 and SW2-SW3. The triangle is a loop, which lets me observe Spanning Tree preventing it.

| Link | From | To | Purpose |
|---|---|---|---|
| 1 | SW1 eth0 | SW2 eth0 | LACP bond member |
| 2 | SW1 eth1 | SW2 eth1 | LACP bond member |
| 3 | SW1 eth2 | SW3 eth0 | Trunk |
| 4 | SW2 eth2 | SW3 eth1 | Trunk (closes the loop) |
| 5 | PC1 eth0 | SW1 eth3 | VLAN 10 access |
| 6 | PC2 eth0 | SW3 eth3 | VLAN 10 access |
| 7 | PC3 eth0 | SW2 eth3 | VLAN 20 access |
| 8 | PC4 eth0 | SW3 eth4 | VLAN 20 access |

## Addressing and VLAN Table
| Host | VLAN | IP address |
|---|---|---|
| PC1 | 10 | 192.168.10.1/24 |
| PC2 | 10 | 192.168.10.2/24 |
| PC3 | 20 | 192.168.20.1/24 |
| PC4 | 20 | 192.168.20.2/24 |

## Steps
### 1. Starting State
I started the three switches (PCs left off to avoid a loop storm) and ran 'ovs-vsctl show'. Each switch has bridges br0-br3, with ports eth0-eth7 and no VLAN settings, so every port is a plain trunk.
![Initial OVS State](screenshots/initial-SW1.png)
### 2. RSTP
I enabled RSTP on all switches. SW1 has priority 4096 so it wins the root election, SW2 has 8192 as backup, and SW3 keeps the default 32768. On SW3 one uplink is Forwarding and the other is Alternate (blocked): RSTP is keeping the triangle loop-free.
![SW1 Root](screenshots/rstp-SW1.png)
![SW3 Blocked Port](screenshots/rstp-SW3.png)
### 3. VLANs and Trunks
Ports to PCs are access ports ('tag=10' or 'tag=20'). Ports between switches are trunks that allow only VLANs 10 and 20 ('trunk=10,20'). OVS creates a VLAN as soon as a port is tagged, so no VLAN database is needed.
![VLANs on SW3](screenshots/vlans-SW3.png)
### 4. LACP Bond
SW1 and SW2 are joined by two cables, combined into 'bond0' with LACP (active mode) and carrying VLANs 10 and 20. Both member links are enabled and the LACP negotiation succeeded, so the pair acts as one logical trunk.
![LACP status](screenshots/lacp.png)

## Verification
- PC1 to PC2 (both VLAN 10, different switches): replies received, so the trunk carries VLAN 10.
![Same VLAN ping](screenshots/ping-same-vlan\.png)
- PC1 to PC3 (different VLANs): no reply. VLANs are separate broadcast domains and no router is present.
![Cross VLAN ping fails](screenshots/ping-cross-vlan-fail.png)
- The Mac table on SW1 shows each learned MAC with its port and VLAN.
![MAC table](screenshots/fdb.png)

## Packet Capture
![Wireshark](screenshots/wireshark-SW1eth2-to-SW3eth0.png)
On the SW1-SW3 trunk, each frame carries an 802.1Q header with VLAN ID 10. On the link to PC1 the same traffic has no tag, because the switch removes it before delivering to an access port. This is how a single cable carries several VLANs.

## Experiments
**1. Link falure (RSTP):** I removed the SW1-SW3 link during a continous ping. After a short pause the blocked path through SW2 became Forwarding and the ping resumed.

**2. Bond failure (LACP):** I removed one cable of the bond. Traffic continued on the other member.

**3. Wrong VLAN:** I moved PC2's switch port to VLAN 20. PC1 could no longer reach PC2, showing that the VLAN tag on the port controls who can communicate.

## What I Learned
- A VLAN splits one switch into separate broadcast domains.
- A trunk carries several VLANs on one link using 802.1Q tags.
- A loop of switches is dangerous, and RSTP blocks the redundant path and unblocks it when a link fails.
- LACP bundles cables into one logical link with automatic failover.
- Devices in different VLANs need a router to communicate (Lab5).

## Limitations
Port security and BPDU (Bridge Protocol Data Unit) guard are Cisco features not available in Open vSwitch, so they are documented as concepts and not built in this lab.

## Files
- [Lab4](Lab4.gns3project)
- [Wireshark](Lab4-SW1eth2-to-SW3eth0.pcapng)
