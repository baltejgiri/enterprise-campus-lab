# Phase 4. Internet edge

**ENCOR:** 3.2 Layer 3: eBGP (neighbours, best-path selection), OSPF multiple areas, summarisation, filtering, policy-based routing. 4.4 IP SLA
**Fortinet FCP:** routing (OSPF, BGP), SNAT with IP pools, VIPs
**Devices:** EDGE-R1, EDGE-R2, ISP1, ISP2, INET-SRV, REMOTE-PC, FGT-HQ

Status (2026-12-06): built and tested end to end. Both edge routers, both ISPs, eBGP and iBGP, conditional default into OSPF, central NAT PAT, VIP to SRV-DMZ. Path selection, IP SLA, multi-area OSPF and PBR are still open.

---

### Step 4.1. Transit-LAN
- [x] Address FGT-HQ port1, EDGE-R1 and EDGE-R2 from your /29.
- [x] Check: all three ping each other.

### Step 4.2. OSPF on the Transit-LAN
- [x] Area 0 on the Transit-LAN and the edge routers' loopbacks. Loopbacks as router IDs.
- [ ] Choose the DR and BDR on purpose. Should the FortiGate be DR on a shared segment? Write down why or why not.
- [ ] Check: FULL with the right roles (FULL/DR, FULL/BDR, 2WAY/DROTHER where expected).

### Step 4.3. The simulated internet
- [x] ISP1 and ISP2: each its own AS, a link to each other, INET-SRV and REMOTE-PC behind them. Give INET-SRV a "public" address from the documentation ranges.
- [ ] Check: ISP1 and ISP2 exchange routes over eBGP.

### Step 4.4. eBGP to the ISPs
- [x] EDGE-R1 ↔ ISP1 and EDGE-R2 ↔ ISP2 on /30s from the documentation ranges.
- [x] HQ uses its own private AS. eBGP to each ISP from the directly connected address.
- [x] Advertise only HQ's public block (pick a /28 or /27 from the documentation range for NAT and the VIP).
- [ ] Inbound filtering: accept only a default route, or the full table plus a default. Outbound filtering: only your public block (prevent becoming a transit AS).
- [x] iBGP between EDGE-R1 and EDGE-R2 (loopback to loopback, next-hop-self). Write down why it's needed.
- [x] Check: sessions Established, prefixes received and advertised are exactly what you planned.

### Step 4.5. BGP path selection
- [ ] Outbound: ISP1 primary with local preference on EDGE-R1.
- [ ] Inbound: make ISP2 the backup with AS-path prepending on EDGE-R2.
- [ ] Explore one at a time and note the winner each time: weight, local preference, AS-path length, origin, MED.
- [ ] Recite the best-path order in your journal, then check it against Cisco's documentation.
- [ ] Break it: wrong neighbour AS, wrong update source, missing route for a network statement. Note each state (Idle, Active, OpenSent) and the log.

### Step 4.6. Default route into OSPF
- [x] EDGE-R1 and EDGE-R2 originate a default into OSPF, only while they have a BGP default (conditional).
- [x] Check: the default reaches the FortiGate and then the cores. The cores' default points at the FortiGate.

### Step 4.7. Outbound NAT on the FortiGate
- [x] Policy INSIDE → WAN: USERS, STAFF and MGMT subnets out, with NAT and logging.
- [ ] Try both NAT types: interface address, then an IP pool from your public block (overload).
- [ ] Check: PC1 reaches INET-SRV. The session table shows the source NAT. The log shows the translation.

### Step 4.8. Publish SRV-DMZ (VIP)
- [x] A VIP mapping a public address from your block to SRV-DMZ, only the service port it offers.
- [x] Policy WAN → DMZ with the VIP as destination.
- [x] Make sure the edge routers and ISPs can route the VIP address back to the FortiGate.
- [ ] Check: REMOTE-PC reaches the DMZ service on the public address. Debug flow shows the DNAT. Nothing else on SRV-DMZ is reachable.
- [ ] Explore: hairpin. Can PC1 reach the DMZ service on its public address? What does it take?

### Step 4.9. Multi-area OSPF
- [ ] Move the campus (both cores, VLAN 900, both FortiGate uplinks) into area 10. FGT-HQ becomes the ABR between area 10 and area 0.
- [ ] Summarise HQ as 10.10.0.0/16 on the ABR toward area 0.
- [ ] Check: the edge routers see one summary instead of each VLAN. Name the LSA types you see in each area.
- [ ] Make area 10 stub, then totally stubby. What disappears from the cores' tables each time?
- [ ] Filter one prefix at the ABR and prove it's gone downstream. Remove the filter.

### Step 4.10. IP SLA and tracking
- [ ] IP SLA on EDGE-R1 pinging an address beyond ISP1 (INET-SRV, not the ISP's interface: why?).
- [ ] Track it, and withdraw EDGE-R1's default (or lower its preference) when the probe fails.
- [ ] Check: shut ISP1's far side. Traffic moves to ISP2. Time it. Restore.

### Step 4.11. Policy-based routing
- [ ] PBR on the edge: STAFF traffic leaves via ISP2, everyone else via ISP1.
- [ ] Check with traceroute from PC2 and PC1, and the route-map match counters.
- [ ] Write down what happens to PBR traffic if ISP2 is down, and how tracking can fix it.

**Done when:** HQ reaches the internet through the path you chose, fails over to the other ISP, REMOTE-PC reaches the DMZ service through the VIP, and the OSPF areas summarise as planned.
