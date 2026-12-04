# Enterprise Campus Lab

A full enterprise network built in EVE-NG for a fictional company, **Kestrel Ridge Logistics (KRL)**: an HQ campus, an internet edge with two ISPs, and two branches. It's one lab with two goals:

- **Cisco CCNP ENCOR (350-401)**: every blueprint topic is built, broken and fixed here, or listed as theory where the lab can't do it.
- **Fortinet**: the FCP FortiGate Administrator exam and the hands-on troubleshooting a NOC role expects.

The workbook has **tasks and checks only, no configurations**. You work out every command yourself. That's the point.

## Topology at a glance

- **HQ campus:** Layer 3 collapsed core (two cores, HSRP gateways, MST, OSPF), two Layer 2 access switches, a services server and an admin host.
- **Edge:** a FortiGate (internet, DMZ, branch VPN) and two edge routers running eBGP to two ISPs.
- **Branch 1:** a FortiGate behind carrier NAT, route-based IPsec to HQ.
- **Branch 2:** a Cisco router with GRE over IPsec, EIGRP, redistribution and VRF-lite.
- **Extras outside EVE-NG:** a Catalyst 8000v in Cisco CML for NETCONF/RESTCONF, and a Catalyst 9800-CL wireless controller.

```mermaid
flowchart TB
    subgraph NET["Simulated internet"]
        direction LR
        ISP1["ISP1"]
        ISP2["ISP2"]
        ILAN(["Internet-LAN"])
        INETSRV["INET-SRV"]
        REMOTEPC["REMOTE-PC"]
    end

    subgraph EDGE["HQ edge"]
        direction LR
        EDGE1["EDGE-R1"]
        EDGE2["EDGE-R2"]
        TLAN(["Transit-LAN /29"])
        FGT["FGT-HQ<br/>FortiGate"]
        DMZ["SRV-DMZ<br/>VLAN 40 DMZ"]
    end

    subgraph HQ["HQ campus"]
        direction TB
        CORE1["CORE-SW1<br/>L3 core"]
        CORE2["CORE-SW2<br/>L3 core"]
        SRVINT["SRV-INT<br/>services, VLAN 30"]
        ACC1["ACC-SW1"]
        ACC2["ACC-SW2"]
        PC1["PC1<br/>VLAN 10"]
        PC2["PC2<br/>VLAN 20"]
        CL1["Client-1<br/>VLAN 99"]
        PC3["PC3<br/>VLAN 10"]
        PC4["PC4<br/>VLAN 20"]
    end

    subgraph BR1["Branch 1"]
        direction TB
        NATR["NAT-R<br/>carrier NAT"]
        FGTBR["FGT-BR<br/>FortiGate"]
        PC5["PC5"]
    end

    subgraph BR2["Branch 2"]
        direction TB
        BR2R["BR2-R<br/>VRF CORP / GUEST"]
        BR2SW["BR2-SW"]
        PC6["PC6<br/>CORP"]
        PC7["PC7<br/>GUEST"]
    end

    ISP1 ---|"Gi0/1 - Gi0/1"| ISP2
    ISP1 ---|"Gi0/2"| ILAN
    ILAN --- INETSRV
    ILAN --- REMOTEPC

    ISP1 ---|"Gi0/0 - Gi0/0"| EDGE1
    ISP2 ---|"Gi0/0 - Gi0/0"| EDGE2
    EDGE1 ---|"Gi0/2 - Gi0/2"| EDGE2
    EDGE1 ---|"Gi0/1"| TLAN
    EDGE2 ---|"Gi0/1"| TLAN
    TLAN ---|"port1"| FGT
    FGT ---|"port3"| DMZ

    FGT ---|"port2 - Gi0/0<br/>10.255.10.0/30"| CORE1
    CORE1 ===|"Po1 LACP<br/>Gi0/1 + Gi0/2"| CORE2
    CORE1 ---|"Gi1/1"| SRVINT
    CORE1 ---|"Gi0/3 - Gi0/0"| ACC1
    CORE2 ---|"Gi0/3 - Gi0/1"| ACC1
    CORE1 ---|"Gi1/0 - Gi0/0"| ACC2
    CORE2 ---|"Gi1/0 - Gi0/1"| ACC2
    ACC1 ---|"Gi0/2"| PC1
    ACC1 ---|"Gi0/3"| PC2
    ACC1 ---|"Gi1/0"| CL1
    ACC2 ---|"Gi0/2"| PC3
    ACC2 ---|"Gi0/3"| PC4

    ISP2 ---|"Gi0/2 - Gi0/0"| NATR
    NATR ---|"Gi0/1 - port1"| FGTBR
    FGTBR ---|"port2"| PC5

    ISP1 ---|"Gi0/3 - Gi0/0"| BR2R
    BR2R ---|"Gi0/1 - Gi0/0<br/>trunk"| BR2SW
    BR2SW ---|"Gi0/1"| PC6
    BR2SW ---|"Gi0/2"| PC7

    FGTBR -. "IPsec, NAT-T" .- FGT
    BR2R -. "GRE over IPsec" .- EDGE1
```

More views (HQ Layer 2 with VLANs, MST and HSRP, and the routing domains) are in [docs/diagrams.md](docs/diagrams.md). Design details, addressing and node roles: [docs/design.md](docs/design.md).

## Workbook

| # | Phase | Main topics | Status |
|---|---|---|---|
| 0 | [Plan and document](workbook/00-plan-and-document.md) | Address plan, VLSM, NetBox, diagrams, licence check | In progress |
| 1 | [Campus Layer 2](workbook/01-campus-layer2.md) | VLANs, trunks, LACP, MST, STP guards | VLANs, trunks, LACP done. MST next |
| 2 | [Campus Layer 3](workbook/02-campus-layer3.md) | SVIs, HSRP/VRRP, OSPFv2/v3, CEF, ACLs, DHCP relay, IPv6 | |
| 3 | [FortiGate HQ edge](workbook/03-fortigate-hq.md) | Interfaces, admin hardening, OSPF, policies, debug flow, sniffer | |
| 4 | [Internet edge](workbook/04-internet-edge.md) | eBGP, path selection, NAT, VIP, multi-area OSPF, IP SLA, PBR | |
| 5 | [Branches and WAN](workbook/05-branches-wan.md) | FortiGate IPsec with NAT-T, GRE over IPsec, EIGRP, redistribution, VRF-lite | |
| 6 | [IP services and assurance](workbook/06-ip-services-assurance.md) | NTP, syslog, SNMPv3, NetFlow, SPAN, debugs, NAT, QoS, multicast | |
| 7 | [Security hardening](workbook/07-security-hardening.md) | AAA (TACACS+/RADIUS), management plane, CoPP, Layer 2 security, 802.1X | |
| 8 | [Automation](workbook/08-automation.md) | Python, JSON, Ansible, EEM, NETCONF/RESTCONF/YANG, FortiOS API | |
| 9 | [Wireless](workbook/09-wireless.md) | 9800-CL tags, WLAN security, AP join, roaming, RF | |
| 10 | [NOC drills and interview prep](workbook/10-noc-drills.md) | Fault drills, log analysis, final test plan, portfolio | |
| – | [Theory only](workbook/11-theory-only.md) | SD-WAN, SD-Access, LISP/VXLAN, FortiGate HA and security profiles | |

Blueprint mapping: [docs/blueprint-coverage.md](docs/blueprint-coverage.md). Diagrams: [docs/diagrams.md](docs/diagrams.md).

## How to use it

1. Work through the phases in order. Each step ends with checks: don't move on until they pass.
2. Tick boxes as you go and commit often, so the history shows the build.
3. Every "break it" task is a troubleshooting rep. Write it up with [journal/TICKET-TEMPLATE.md](journal/TICKET-TEMPLATE.md).
4. Keep NetBox (or your source of truth) in step with the lab.
5. Never commit passwords, keys or tokens.

## What you need

- EVE-NG (Community is fine), about 24–32 GB RAM for the full lab.
- Images: Cisco IOSv and IOSv-L2, FortiGate VM (free permanent trial, one per FortiCare account, so two accounts for two FortiGates), VPCS, a small Linux image for servers and the admin host.
- Optional: Cisco CML for a Catalyst 8000v, and a Catalyst 9800-CL VM.

The FortiGate trial limits interfaces, policies and routes. The design is built around that, see [docs/design.md](docs/design.md#fortigate-permanent-trial-limits).
