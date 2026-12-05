# Enterprise Campus Lab

A full enterprise network built in EVE-NG for a fictional company, **Kestrel Ridge Logistics (KRL)**: an HQ campus, an internet edge with two ISPs, and two branches. It's one lab with two goals:

- **Cisco CCNP ENCOR (350-401)**: every blueprint topic is built, broken and fixed here, or listed as theory where the lab can't do it.
- **Fortinet**: the FCP FortiGate Administrator exam and the hands-on troubleshooting a NOC role expects.

The workbook has **tasks and checks only, no configurations**. You work out every command yourself. That's the point.

## Topology at a glance

- **HQ campus:** Layer 3 collapsed core (two cores, HSRP gateways, MST, OSPF), two Layer 2 access switches, a services server and an admin host.
- **Edge:** a FortiGate (internet, DMZ, branch VPN) with a routed uplink to each core, and two edge routers running eBGP to two ISPs.
- **Branch 1:** a FortiGate behind carrier NAT, route-based IPsec to HQ.
- **Branch 2:** a Cisco router with GRE over IPsec, EIGRP, redistribution and VRF-lite.
- **Extras outside EVE-NG:** a Catalyst 8000v in Cisco CML for NETCONF/RESTCONF, and a Catalyst 9800-CL wireless controller.

![KRL physical topology](diagrams/krl-1-physical-topology.png)

All diagrams (physical, HQ Layer 2, routing) are in [diagrams/](diagrams/): the draw.io source [krl-network.drawio](diagrams/krl-network.drawio) and a PDF export [krl-network.pdf](diagrams/krl-network.pdf). Design details, addressing and node roles: [docs/design.md](docs/design.md).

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

Blueprint mapping: [docs/blueprint-coverage.md](docs/blueprint-coverage.md). Diagrams: [diagrams/](diagrams/). Planning sheets (write your commands before touching the CLI): [planning/](planning/).

## How to use it

1. Work through the phases in order. Each step ends with checks: don't move on until they pass.
2. Tick boxes as you go and commit often, so the history shows the build.
3. Before each build step, plan the commands in a sheet from [planning/](planning/) (the [baseline config planner](planning/baseline-config-planner.xlsx) for Step 1.1, the [MST planner](planning/mst-planner.xlsx) for Steps 1.6 and 1.7).
4. Every "break it" task is a troubleshooting rep. Write it up with [journal/TICKET-TEMPLATE.md](journal/TICKET-TEMPLATE.md).
5. Keep NetBox (or your source of truth) in step with the lab.
6. Never commit passwords, keys or tokens.

## What you need

- EVE-NG (Community is fine), about 24–32 GB RAM for the full lab.
- Images: Cisco IOSv and IOSv-L2, FortiGate VM (free permanent trial, one per FortiCare account, so two accounts for two FortiGates), VPCS, a small Linux image for servers and the admin host.
- Optional: Cisco CML for a Catalyst 8000v, and a Catalyst 9800-CL VM.

The FortiGate trial caps CPU and RAM, and may cap policies and routes. Interfaces tested fine up to five. Details in [docs/design.md](docs/design.md#fortigate-permanent-trial-limits).
