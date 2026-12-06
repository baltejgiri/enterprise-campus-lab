# Design: Kestrel Ridge Logistics (KRL)

KRL is a fictional logistics company with a headquarters and two branches. Everything in this lab is built for it, so the documentation reads like a real customer network.

## Design decisions

| Decision | Choice | Why |
|---|---|---|
| Campus design | Layer 3 collapsed core: two cores with HSRP gateways, Layer 2 access switches | Matches production campuses and ENCOR. The FortiGate handles north-south traffic only |
| Spanning tree | MST, region `KRL-HQ`, revision 1 | The design that scales, and an ENCOR favourite |
| Gateway redundancy | HSRP version 2, active role split between the cores | Load sharing that lines up with the MST roots |
| Inside routing | OSPF (area 0 first, multi-area in Phase 4) | ENCOR's core IGP, and the FortiGate speaks it |
| Internet | eBGP from two edge routers to two ISPs | ENCOR BGP path selection |
| Branch 1 | FortiGate route-based IPsec, behind carrier NAT (NAT-T) | FCP IPsec and NOC tunnel troubleshooting |
| Branch 2 | Cisco GRE over IPsec, EIGRP, redistribution, VRF-lite | ENCOR virtualization, EIGRP, redistribution |
| FortiGate uplink | One routed /30 to CORE-SW1. CORE-SW2 reaches the FortiGate through OSPF over VLAN 900 | The trial allows three FortiGate ports. There's only one FortiGate (no HA on the trial), so it's the single point of failure either way |
| FortiGate licence | Free permanent trial, design kept within its limits | No cost |
| Services | One Linux server (SRV-INT): DHCP, RADIUS/TACACS+, syslog, NetFlow collector, TFTP backups | One realistic server instead of many nodes |
| Admin host | Client-1 in the MGMT VLAN: browser, SSH, Python, Ansible | Management only from MGMT |
| Model-driven automation | Catalyst 8000v in Cisco CML | IOSv has no NETCONF/RESTCONF |

## FortiGate permanent-trial limits

The permanent trial gives 1 vCPU, 2 GB RAM, low encryption and no FortiGuard updates. One trial per FortiCare account. Fortinet's documentation also mentions caps of about 3 interfaces, 3 policies and 3 routes.

**Tested on FGT-HQ (FortiOS 7.6.8):** the licence shows model EVAL, 1 CPU, 2048 MB, 2 VDOMs. Once the licence is valid, **only port1–port3 exist**. An earlier test that addressed five ports ran before the cap was enforced. Policy and route caps are still untested.

- **FGT-HQ uses three ports:** port1 WAN (Transit-LAN to the edge routers), port2 INSIDE (/30 to CORE-SW1), port3 DMZ (SRV-DMZ). CORE-SW2 Gi0/0 stays shut, its /30 reserved.
- If CORE-SW1 or the port2 link fails, the campus keeps working inside (HSRP and MST move to CORE-SW2) but loses internet, DMZ and VPN. A later exercise: replace the /30 with a shared transit VLAN that both cores join.
- Activating the licence needs internet from a FortiGate port. With three ports, connect one temporarily to a network with internet access, activate, then put it back. Set plain DNS (8.8.8.8) if the licence daemon can't resolve Fortinet's servers.
- The default `fortilink` interface uses 10.255.1.1/24, inside the infrastructure block. Delete it or never allocate 10.255.1.0/24.
- Routes come from OSPF and BGP, not static routes.
- Policies are budgeted per phase. One policy can list several source and destination interfaces. When a later phase needs a slot, retire an earlier test policy and write down what you removed.
- FGT-BR needs its own trial on a second FortiCare account.
- Not possible on the trial, studied from documentation and training only: SD-WAN, FGCP HA, security profiles (AV, IPS, web filter), ZTNA.

## Addressing

| Block | Use |
|---|---|
| 10.10.0.0/16 | HQ |
| 10.20.0.0/16 | Branch 1 |
| 10.30.0.0/16 | Branch 2 |
| 10.255.0.0/16 | Infrastructure: point-to-point links, loopbacks, tunnels |
| 203.0.113.0/24, 198.51.100.0/24 | "Public" internet side (documentation ranges) |
| 2001:db8::/32 | IPv6 (documentation range): HQ 2001:db8:10::/48 |

### HQ VLANs and gateways (HSRP version 2)

| VLAN | Name | Subnet | Virtual IP | CORE-SW1 | CORE-SW2 | HSRP active and MST root |
|---|---|---|---|---|---|---|
| 10 | USERS | 10.10.0.0/24 | .1 | .2 | .3 | CORE-SW1 (MST 1) |
| 20 | STAFF | 10.10.1.0/25 | .1 | .2 | .3 | CORE-SW2 (MST 2) |
| 30 | SERVERS | 10.10.1.128/27 | .129 | .130 | .131 | CORE-SW2 (MST 2) |
| 99 | MGMT | 10.10.1.160/27 | .161 | .162 | .163 | CORE-SW1 (MST 1) |
| 40 | DMZ | 10.10.1.192/28 | on FGT-HQ port3 (.193) | – | – | – |
| 900 | CORE-TRANSIT | 10.255.10.8/30 | – | .9 | .10 | cores only |
| 998 | PARKING | none | – | – | – | unused ports |
| 999 | NATIVE | none | – | – | – | trunk native VLAN, carries nothing |

Access switch management: ACC-SW1 10.10.1.164, ACC-SW2 10.10.1.165, default gateway 10.10.1.161. Client-1 10.10.1.170.
DHCP pools: USERS 10.10.0.50–250, STAFF 10.10.1.20–120.

### Routed links

| Link | Subnet | Addresses |
|---|---|---|
| FGT-HQ port2 ↔ CORE-SW1 Gi0/0 | 10.255.10.0/30 | FGT .1, CORE-SW1 .2 |
| CORE-SW2 Gi0/0 (parked) | 10.255.10.4/30 | reserved, CORE-SW2 .6, interface shut |
| CORE-SW1 ↔ CORE-SW2 (VLAN 900 over Po1) | 10.255.10.8/30 | CORE-SW1 .9, CORE-SW2 .10 |
| Transit-LAN (FGT-HQ port1, EDGE-R1, EDGE-R2) | 10.255.20.0/29 | FGT .1, EDGE-R1 .2, EDGE-R2 .3 |
| EDGE-R1 ↔ ISP1 | 203.0.113.0/30 | ISP1 .1, EDGE-R1 .2 |
| EDGE-R2 ↔ ISP2 | 203.0.113.4/30 (planned) | ISP2 .5, EDGE-R2 .6 |
| Loopbacks | /32s from 10.255.255.0/24 | CORE-SW1 .1, CORE-SW2 .2, FGT-HQ router ID .3, EDGE-R1 .11, EDGE-R2 .12 |

### Internet side

| Item | Value |
|---|---|
| HQ AS | 65010 (private) |
| ISP1 / ISP2 AS | 64501 / 64502 (documentation range) |
| HQ public block | 198.51.100.16/28, advertised by the edge routers, static route to FGT-HQ |
| Outbound NAT | IP pool `POOL-HQ-PAT` 198.51.100.17 (overload) |
| Internet-LAN (ISP1 Gi0/2) | 203.0.113.64/27: ISP1 .65, INET-SRV .66, REMOTE-PC .67 |
| Simulated internet host | 8.8.8.8 as a loopback on ISP1 (test target only) |
| eBGP filtering | In: default route only. Out: only 198.51.100.16/28 |
| Default into OSPF | EDGE routers, `default-information originate` (only while the BGP default exists) |

## Trunks

| Link | Allowed VLANs | Native |
|---|---|---|
| Core ↔ access | 10, 20, 99 | 999 |
| Po1 core ↔ core (LACP) | 10, 20, 30, 99, 900 | 999 |

## MST

Region `KRL-HQ`, revision 1, on all four switches.

| Instance | VLANs | Root primary | Root secondary |
|---|---|---|---|
| 0 (IST) | everything else | CORE-SW1 | CORE-SW2 |
| 1 | 10, 99 | CORE-SW1 | CORE-SW2 |
| 2 | 20, 30 | CORE-SW2 | CORE-SW1 |

## Nodes

| Node | Role |
|---|---|
| CORE-SW1, CORE-SW2 | Collapsed core: gateways (HSRP), OSPF, MST roots, ACLs, DHCP relay |
| ACC-SW1, ACC-SW2 | Access: user ports, Layer 2 security, management SVI only |
| FGT-HQ | HQ edge firewall: internet, DMZ, branch VPN |
| EDGE-R1, EDGE-R2 | Internet edge routers: OSPF inside, eBGP to the ISPs |
| ISP1, ISP2, INET-SRV, REMOTE-PC | Simulated internet |
| NAT-R, FGT-BR, PC5 | Branch 1, behind carrier NAT |
| BR2-R, BR2-SW, PC6, PC7 | Branch 2, Cisco only |
| SRV-INT | Services server (VLAN 30) |
| SRV-DMZ | Public-facing server behind the FortiGate |
| Client-1 | Admin and automation host (VLAN 99) |
| PC1–PC4 | HQ users (VPCS) |

Outside EVE-NG: a Catalyst 8000v in Cisco CML (NETCONF/RESTCONF) and a Catalyst 9800-CL wireless controller VM.
