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

**Tested on FGT-HQ (FortiOS 7.6.8):** the licence shows model EVAL, 1 CPU, 2048 MB, 2 VDOMs. Once the licence is valid, **only port1–port3 exist**. An earlier test that addressed five ports ran before the cap was enforced. The policy cap is real: a 4th firewall policy is refused with "reached the maximum number of entries". IPsec proposals are limited to low encryption: AES is rejected, so the tunnels use `des-sha256` (lab only, never in production).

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
| EDGE-R2 ↔ ISP2 | 203.0.113.4/30 | ISP2 .5, EDGE-R2 .6 |
| EDGE-R1 ↔ EDGE-R2 (iBGP and OSPF) | 10.255.20.8/30 | EDGE-R1 .9, EDGE-R2 .10 |
| ISP1 ↔ ISP2 | 203.0.113.8/30 | ISP1 .9, ISP2 .10 |
| ISP1 ↔ BR2-R | 203.0.113.16/30 | ISP1 .17, BR2-R .18 |
| ISP2 ↔ NAT-R | 203.0.113.12/30 | ISP2 .13, NAT-R .14 |
| NAT-R ↔ FGT-BR port1 (carrier NAT inside) | 100.64.10.0/30 | NAT-R .1, FGT-BR .2 |
| GRE over IPsec BR2-R ↔ EDGE-R1 (Tunnel0) | 10.255.30.0/30 | EDGE-R1 .1, BR2-R .2 |
| IPsec BR1 FGT-HQ ↔ FGT-BR (tunnel interfaces) | 10.255.40.0/30 | FGT-HQ .1, FGT-BR .2 |
| Loopbacks | /32s from 10.255.255.0/24 | CORE-SW1 .1, CORE-SW2 .2, FGT-HQ router ID .3, EDGE-R1 .11, EDGE-R2 .12, BR2-R .21, FGT-BR router ID .31 |

### Internet side

| Item | Value |
|---|---|
| HQ AS | 65010 (private) |
| ISP1 / ISP2 AS | 64501 / 64502 (documentation range) |
| HQ public block | 198.51.100.16/28, advertised by the edge routers, static route to FGT-HQ |
| Outbound NAT | IP pool `POOL-HQ-PAT` 198.51.100.17 (overload) |
| FGT-HQ IPsec gateway for Branch 1 | 198.51.100.18 (secondary on port1) |
| VIP | 198.51.100.20:80 → SRV-DMZ 10.10.1.194:80 |
| Internet-LAN (ISP1 Gi0/2) | 203.0.113.64/27: ISP1 .65, INET-SRV .66, REMOTE-PC .67 |
| Simulated internet host | 8.8.8.8 as a loopback on ISP1 (test target only) |
| eBGP filtering | In: default route only. Out: only 198.51.100.16/28 |
| Default into OSPF | EDGE routers, `default-information originate` (only while the BGP default exists) |

### Branches

| Site | Subnet | Gateway | Notes |
|---|---|---|---|
| Branch 1 LAN | 10.20.0.0/24 | FGT-BR port2 10.20.0.1 | DHCP on FGT-BR, .100–.200. PC5 |
| Branch 2 CORP (VLAN 10, VRF CORP) | 10.30.10.0/24 | BR2-R Gi0/1.10 10.30.10.1 | PC6 |
| Branch 2 GUEST (VLAN 20, VRF GUEST) | 10.30.20.0/24 | BR2-R Gi0/1.20 10.30.20.1 | PC7, internet only |

## FortiGate policies and NAT (within the 3-policy cap)

FGT-HQ, central NAT on:

| # | Name | From → to | Addresses | Service |
|---|---|---|---|---|
| 1 | HQ-OUT | INSIDE → port1, port3, BR1 | N-HQ → all | ALL |
| 2 | BRANCHES-to-HQ-and-spokes | port1, BR1 → INSIDE, port1, BR1 | N-BR1, N-BR2 → N-HQ, N-BR1, N-BR2 | ALL |
| 3 | WAN-to-DMZ-web | port1, BR1 → port3 | all → SRV-DMZ (VIP for internet) | HTTP, PING |

- Central SNAT rule 1: INSIDE → port1, N-HQ to the internal ranges, no NAT. Rule 2: INSIDE → port1, N-HQ to anything else, PAT to `POOL-HQ-PAT`. Branch traffic hairpinning through HQ matches neither, so it is not translated.
- Branch to branch goes through HQ (hub and spoke). Branch 2 GUEST never reaches it, because only VRF CORP is in the tunnel.
- Implicit-deny logging is on, so blocked flows show in the forward-traffic log.

FGT-BR: policy 1 LAN ↔ HQ tunnel (N-BR1-LAN, N-HQ, N-BR2 both ways), policy 2 LAN → internet with NAT. Its DHCP server must have `vci-match` off, or it only answers FortiSwitch/FortiExtender clients.

## VPNs

| Tunnel | Type | Routing | Notes |
|---|---|---|---|
| Branch 1 FGT-BR ↔ FGT-HQ | Route-based IPsec, IKEv2, PSK, DPD, NAT-T | OSPF area 0, point-to-point over the tunnel | FGT-BR is behind NAT-R, so IKE moves to UDP 4500. `transport udp` set on both sides: FortiOS 7.6 `auto` fell back to TCP 443 and stalled |
| Branch 2 BR2-R ↔ EDGE-R1 | GRE over IPsec (IKEv2 profile on Tunnel0) | EIGRP named mode AS 100 in VRF CORP, redistributed with OSPF on EDGE-R1 | Tags stop redistribution loops; Branch 2's own prefixes are denied back into EIGRP |

Pre-shared keys are kept outside this repo.

## Monitoring (NOC view)

- A monitoring host sits in MGMT VLAN 99 at 10.10.1.180, on CORE-SW1 Gi1/2 (access, PortFast, BPDU Guard). It runs `snmp_exporter` and `blackbox_exporter` for Prometheus and Grafana outside the lab.
- SNMPv3 read-only (authPriv, SHA/AES) on every KRL-owned device: cores, access switches, edge routers, BR2-R, BR2-SW and both FortiGates. On Cisco the group is limited by ACL `ACL-SNMP-NOC` to 10.10.1.180. On the FortiGates SNMP is allowed on FGT-HQ port2 and on FGT-BR's tunnel interface.
- The ISPs and NAT-R are only pinged, because a customer doesn't poll its provider's routers. ISP2 is pinged on 203.0.113.10, since it doesn't advertise its EDGE-R2 link or loopback.
- BR2-SW management: SVI Vlan10 10.30.10.2, default route to 10.30.10.1.
- FGT-HQ group `G-INTERNAL` includes `N-INFRA` 10.255.0.0/16, so HQ traffic to links and loopbacks isn't NAT'd.
- Dashboard: health ratios (reachability, SNMP, IPsec, BGP, OSPF, services), node grid, BGP/OSPF/HSRP/IPsec state tables, tunnel throughput, latency, FortiGate CPU/memory/sessions and per-device interface traffic and status. End-user PCs are not monitored.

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
