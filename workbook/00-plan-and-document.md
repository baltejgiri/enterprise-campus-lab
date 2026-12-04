# Phase 0. Plan and document

**ENCOR:** 1.1 Enterprise network design (2-tier, 3-tier, fabric), high availability techniques
**Fortinet / NOC:** licence limits, designing within constraints, documentation habits

Tasks only. You work out every command yourself. Tick a box when it's done, and don't move on until the step's checks pass.

---

### Step 0.1. Company address plan
- [ ] Reserve one /16 per site: HQ 10.10.0.0/16, Branch 1 10.20.0.0/16, Branch 2 10.30.0.0/16.
- [ ] Reserve 10.255.0.0/16 for infrastructure: point-to-point links, loopbacks and tunnels.
- [ ] Use the documentation ranges for the "public" side: 203.0.113.0/24 and 198.51.100.0/24.
- [ ] Reserve an IPv6 /48 per site from 2001:db8::/32 (used in Phase 2).
- [ ] Write down why one /16 per site helps route summarisation and firewall address objects.

### Step 0.2. Size the HQ subnets (VLSM)
Rule: take today's host count, add 30–50% for growth, round up to a power of two, and remember to subtract 2.

| VLAN | Name | Hosts needed | Prefix | Network | Gateway | DHCP pool |
|---|---|---|---|---|---|---|
| 10 | USERS | ~150 | | | | |
| 20 | STAFF | ~60 | | | | |
| 30 | SERVERS | ~20 | | | | static |
| 40 | DMZ | <10 | | | | static |
| 99 | MGMT | ~20 | | | | static |
| 999 | NATIVE | 0 | none | | | |
| 998 | PARKING | 0 | none | | | |

- [ ] Allocate the largest subnet first, then the next largest, so nothing overlaps.
- [ ] For each subnet, note the network, first host, last host and broadcast.
- [ ] Set an address convention: first host = HSRP virtual IP, next two = CORE-SW1 and CORE-SW2, then other infrastructure, then the DHCP pool.
- [ ] Compare your answer with [docs/design.md](../docs/design.md).

### Step 0.3. Infrastructure addressing
- [ ] Transit-LAN (EDGE-R1, EDGE-R2, FGT-HQ port1): three devices, so pick the right prefix.
- [ ] Each router-to-ISP link: a /30. Write a note comparing /30 and /31.
- [ ] A /32 loopback for every router and Layer 3 switch.
- [ ] Tunnel subnets for Branch 1 (IPsec) and Branch 2 (GRE).
- [ ] Check: everything comes from 10.255.0.0/16 or the documentation ranges.

### Step 0.4. Source of truth (NetBox)
- [ ] Tenant, region, sites (HQ, BR1, BR2, ISP), and a tag for lab objects.
- [ ] Every device and cable, status "planned". Change a device to "active" when it's configured.
- [ ] IPAM: site aggregates or containers, every VLAN, every prefix linked to its VLAN, every gateway and management IP on the right interface. HSRP virtual IPs get the HSRP role.
- [ ] Check: each /16's child-prefix view shows no overlaps and the free space you expect.

### Step 0.5. Port and link table
- [ ] List every link from the lab topology: device, interface, connected to, mode (access, trunk, routed), VLANs.
- [ ] Confirm the real cabling with CDP or LLDP once devices are up. Emulator port numbering can surprise you.

### Step 0.6. Design decisions (one-line reason for each)
- [x] Layer 3 collapsed core with SVIs and HSRP, FortiGate at the edge.
- [ ] Compare in writing: 2-tier collapsed core, 3-tier, and routed access (Layer 3 to the access switch). When would KRL outgrow a collapsed core?
- [ ] Spanning tree: MST (instance plan in [docs/design.md](../docs/design.md)).
- [ ] Core-to-core link: LACP EtherChannel.
- [ ] VTP transparent, DTP off, native VLAN 999 unused.
- [ ] Management: VLAN 99, SSH only.
- [ ] Routing: OSPF area 0 in the campus, user SVIs passive.
- [ ] DHCP: central server on SRV-INT plus relay on the cores.
- [ ] High availability: list every single point of failure left in this design (hint: there's only one FortiGate). What would an FGCP HA pair add?

### Step 0.7. FortiGate licence check
- [x] Start FGT-HQ and read its licence with the VM licence debug command (2026-12-04: EVAL, 1 CPU, 2048 MB, 2 VDOMs).
- [x] Interface test: port1–port5 all took addresses with no licence error, so the 4-port design (port1 WAN, port2 CORE-SW1, port3 CORE-SW2, port4 DMZ) fits.
- [ ] Test the policy cap: create test policies until one is refused (or you reach 5), then delete them.
- [ ] Test the route cap the same way with static routes.
- [ ] Remove the default `fortilink` interface or note that 10.255.1.0/24 is taken.
- [ ] Draft a policy budget across all phases (inside → internet, inside → DMZ, internet → DMZ via VIP, branch VPN). Decide what you'll retire when the limit bites.
- [ ] Plan a second FortiCare account for FGT-BR.

### Step 0.8. Diagrams
- [x] Reference diagrams: [diagrams/](../diagrams/) (draw.io source and PDF: physical, HQ Layer 2, routing domains).
- [ ] Your own Layer 2 diagram: add your guess at which ports block in each MST instance, then compare with the lab in Phase 1.
- [ ] Layer 3 diagram: subnets, gateways, OSPF areas, Transit-LAN, BGP sessions, tunnels, loopbacks.

**Done when:** the address plan, NetBox, the port table and both diagrams agree with each other.
