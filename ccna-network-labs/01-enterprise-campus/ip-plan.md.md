\# IP and VLAN Plan



\## VLANs and gateways



| VLAN | Name | Subnet | HSRP VIP | R1 | R2 | Active router |

|---|---|---|---|---|---|---|

| 10 | Finance | 192.168.10.0/24 | .1 | .2 | .3 | R1 |

| 20 | HR | 192.168.20.0/24 | .1 | .2 | .3 | R1 |

| 30 | Sales | 192.168.30.0/24 | .1 | .2 | .3 | R1 |

| 40 | IT | 192.168.40.0/24 | .1 | .2 | .3 | R2 |

| 50 | Guest | 192.168.50.0/24 | .1 | .2 | .3 | R2 |

| 60 | Servers | 192.168.60.0/24 | .1 | .2 | .3 | R2 |

| 99 | Management | 192.168.99.0/24 | .1 | .2 | .3 | R2 |

| 999 | Native / Blackhole | none | - | - | - | - |



VLAN 999 has no subnet. It is the native VLAN on all trunks and the VLAN for

unused (shut down) ports.



\## Routed links



| Link | Subnet | Addresses |

|---|---|---|

| ISP Gi0/1 to R3 Gi0/3 | 203.0.113.0/30 | ISP .1, R3 .2 |

| R3 Gi0/0 to R1 Gi0/0 | 10.0.13.0/30 | R1 .1, R3 .2 |

| R3 Gi0/1 to R2 Gi0/0 | 10.0.23.0/30 | R2 .1, R3 .2 |

| R1 Gi0/2 to R2 Gi0/2 | 10.0.12.0/30 | R1 .1, R2 .2 |



ISP Loopback0 (simulated internet): 8.8.8.8/32



\## Switch management addresses (VLAN 99)



| Switch | IP address |

|---|---|

| DSW1 | 192.168.99.11 |

| DSW2 | 192.168.99.12 |

| ASW1 | 192.168.99.13 |

| ASW2 | 192.168.99.14 |

| ASW3 | 192.168.99.15 |

| ASW4 | 192.168.99.16 |



Default gateway for all switches: 192.168.99.1 (HSRP VIP)



\## DHCP



| Router | Range handed out |

|---|---|

| R1 | .11 to .127 |

| R2 | .128 to .253 |



Pools exist for VLANs 10, 20, 30, 40 and 50. DNS server: 8.8.8.8.

VLAN 60 (Servers) uses a fixed address.



\## Endpoints



| Device | VLAN | Switch port | Address |

|---|---|---|---|

| VPC1 | 10 Finance | ASW1 Gi0/2 | DHCP |

| VPC2 | 20 HR | ASW1 Gi0/3 | DHCP |

| VPC3 | 30 Sales | ASW2 Gi0/2 | DHCP |

| VPC4 | 40 IT | ASW2 Gi0/3 | DHCP |

| VPC5 | 50 Guest | ASW3 Gi0/2 | DHCP |

| SRV1 | 60 Servers | ASW4 Gi0/2 | 192.168.60.10/24, gateway 192.168.60.1 |



\## Key links



| Link | Purpose |

|---|---|

| R1 Gi0/1 to DSW1 Gi0/0 | Trunk (router-on-a-stick) |

| R2 Gi0/1 to DSW2 Gi0/0 | Trunk (router-on-a-stick) |

| DSW1 Gi1/1-2 to DSW2 Gi1/1-2 | LACP EtherChannel Po12 |

| DSW1 Gi0/1, Gi0/2, Gi0/3, Gi1/0 to ASW1 to ASW4 Gi0/0 | Trunks |

| DSW2 Gi0/1, Gi0/2, Gi0/3, Gi1/0 to ASW1 to ASW4 Gi0/1 | Trunks |



\## Spanning tree and HSRP roles



\- DSW1: STP root for VLANs 10, 20, 30, 99; secondary for 40, 50, 60

\- DSW2: STP root for VLANs 40, 50, 60; secondary for 10, 20, 30, 99

\- R1: HSRP priority 110 for VLANs 10, 20, 30; priority 100 for 40, 50, 60, 99

\- R2: HSRP priority 110 for VLANs 40, 50, 60, 99; priority 100 for 10, 20, 30

