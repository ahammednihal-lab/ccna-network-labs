\# Lab 1: Enterprise Campus Network



\## Objective



Design and build a redundant, secure three-tier network for a small company with

Finance, HR, Sales and IT departments, plus Guest and Server networks. The network

must separate departments, survive a router or link failure, give users internet

access and block Guest users from internal networks.



\## Topology



!\[Topology](topology.png)



| Layer | Devices | Role |

|---|---|---|

| Core / gateway | R1, R2 | Inter-VLAN routing, HSRP, OSPF |

| Edge | R3, ISP | NAT/PAT and the simulated internet (8.8.8.8) |

| Distribution | DSW1, DSW2 | Aggregation, LACP EtherChannel, STP roots |

| Access | ASW1 to ASW4 | Endpoint connections, port security |

| Endpoints | VPC1 to VPC5, SRV1 | Test PCs and a server |



All switches are Layer 2 (IOSvL2), so R1 and R2 perform inter-VLAN routing with

router-on-a-stick sub-interfaces. A production network would use Layer 3 switches.



\## IP and VLAN plan



See \[ip-plan.md](ip-plan.md).



\## What I configured



\- OSPF area 0 on R1, R2 and R3, with R3 advertising the default route

\- HSRP on R1 and R2 with load sharing: R1 is active for VLANs 10, 20, 30 and R2 for

&#x20; VLANs 40, 50, 60, 99, with uplink tracking and preempt

\- LACP EtherChannel (Po12) between DSW1 and DSW2

\- Rapid-PVST with DSW1 as root for VLANs 10, 20, 30, 99 and DSW2 for 40, 50, 60

\- DHCP on R1 and R2 with split pools so DHCP survives a router failure

\- NAT/PAT on R3 for internet access

\- ACLs: Finance cannot reach Guest, and Guest cannot reach internal networks

&#x20; but can reach the internet

\- Device hardening: SSH version 2 only, encrypted passwords, login block,

&#x20; port security (sticky), PortFast with BPDU guard, unused ports shut down

&#x20; in VLAN 999, native VLAN 999 on all trunks



\## Testing and results



| Test | Result | Evidence |

|---|---|---|

| EtherChannel Po12 | Up (SU), both links bundled | screenshots/01-etherchannel.png |

| STP root placement | DSW1 root for VLAN 10, DSW2 root for VLAN 40 | screenshots/02-stp-vlan10.png, 03-stp-vlan40.png |

| HSRP | R1 and R2 active for their own VLANs | screenshots/04-hsrp-r1.png, 05-hsrp-r2.png |

| OSPF | R1 and R2 FULL on R3 | screenshots/06-ospf-neighbors.png |

| DHCP | PCs received addresses from both routers | screenshots/07-dhcp.png |

| Internet and NAT | VPC1 reaches 8.8.8.8, NAT table shows translations | screenshots/08-internet-ping.png, 09-nat.png |

| ACL | Finance and Guest cannot reach each other | screenshots/10-acl-finance-guest.png |

| Guest internet | Guest can reach 8.8.8.8 | screenshots/11-guest-internet.png |

| Router failover | R1 link shut, R2 took over HSRP | screenshots/13-failover-router.png |

| EtherChannel failover | One link shut, Po12 stayed up | screenshots/14-failover-etherchannel.png |



\## Problems I solved



\- VPCS endpoints lost their IP addresses after a restart, because the settings

&#x20; had not been saved with the save command.

\- The unused-port ranges I first wrote did not exist on the IOSvL2 image, so I

&#x20; checked the real ports with show ip interface brief and corrected them.

\- The FortiGate VM trial licence was invalid, so it did not forward traffic.

&#x20; I removed it and connected the ISP router directly to R3, which kept the NAT

&#x20; design unchanged.



\## Files



\- configs/: running configs for every device (password hashes removed)

\- screenshots/: test evidence

\- ip-plan.md: VLAN and IP tables

\- topology.png: lab topology

\- enterprise-campus.zip: EVE-NG lab export (import it into EVE-NG)



\## How to open the lab



Import the lab file in EVE-NG, add your own Cisco IOSv and IOSvL2 images

(not included), then start the nodes.

