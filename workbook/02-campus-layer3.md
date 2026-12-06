# Phase 2. Campus Layer 3

**ENCOR:** 3.4 IP services: HSRP, VRRP. 3.2 Layer 3: OSPFv2 and OSPFv3 (network types, passive interfaces, adjacency). 1.6 Hardware switching: CEF, FIB, RIB, adjacency table, CAM, TCAM. 5.2 ACLs
**Devices:** CORE-SW1, CORE-SW2, SRV-INT, PCs

---

### Step 2.1. SVIs and HSRP (the gateways)
- [x] IP routing on both cores.
- [x] SVIs for VLANs 10, 20, 30, 99 on both cores, each core's own address from the design table.
- [x] HSRP version 2, one group per VLAN, virtual IP = first host.
- [x] Priority and preempt: CORE-SW1 active for 10 and 99, CORE-SW2 active for 20 and 30.
- [x] Authentication on every group.
- [x] No SVI for 40, 998 or 999.
- [x] Check: HSRP brief shows the planned active and standby per group, and the active switch matches that VLAN's MST root.
- [ ] Test: shut CORE-SW1's VLAN 10 SVI, confirm CORE-SW2 takes over, bring it back and confirm preempt.
- [ ] Find the HSRP virtual MAC on a PC's ARP table. Work out the group number from it.

### Step 2.2. FHRP comparison
- [ ] Move VLAN 20 to VRRP temporarily. Compare: virtual MAC, default preempt, who can own the virtual IP, timers, standard vs Cisco.
- [ ] Check whether your switch image supports GLBP. Either way, write down how GLBP load-shares (AVG and AVFs) and why it's rare in campuses.
- [ ] Put VLAN 20 back on HSRP.

### Step 2.3. Loopbacks and the core-to-core link
- [x] A loopback on each core for the router ID.
- [x] VLAN 900 SVI on both cores, using 10.255.10.8/30.
- [x] CORE-SW1 Gi0/0: routed port, 10.255.10.2/30 toward the FortiGate, shut until Phase 3.
- [x] CORE-SW2 Gi0/0: routed port, 10.255.10.6/30, shut. It stays shut: the trial FortiGate has three ports, so only CORE-SW1 connects to it.

### Step 2.4. OSPFv2, area 0
- [x] OSPF on the loopbacks, VLAN 900 and both cores' FortiGate links.
- [x] User SVIs (10, 20, 30, 99) advertised but passive.
- [x] Point-to-point network type on VLAN 900 and the /30.
- [x] Check: the cores are FULL over VLAN 900 and each has the other's loopback.
- [ ] Explore: set VLAN 900 back to broadcast. Watch DR/BDR election, compare the hello/dead timers and the LSAs. Put it back.
- [ ] Break it: mismatch the hello timer, then the MTU, then the area. Note the neighbour state and log message each time.

### Step 2.5. How the switch forwards
- [ ] Compare the routing table (RIB) and the CEF table (FIB) for one HQ subnet.
- [ ] Find the adjacency entry for the HSRP standby core's address.
- [ ] Find a PC's MAC in the CAM table.
- [ ] Write a short note: process switching vs fast switching vs CEF, and what the TCAM holds (ACLs, QoS).

### Step 2.6. Filtering between VLANs
- [ ] Named ACLs on the core SVIs: USERS and STAFF reach SERVERS only on the services you name (DNS, HTTP, HTTPS, for example).
- [ ] Only MGMT reaches switch management addresses.
- [ ] Same ACLs on both cores, so they still work after HSRP fails over.
- [ ] Check: test allowed and denied pairs and watch the ACL hit counters.

### Step 2.7. DHCP relay
- [x] SRV-INT (Linux) as the DHCP server: pools for USERS and STAFF, HSRP virtual IP as the default router.
- [ ] Write down why a central server beats pools on the cores.
- [x] Relay (helper address) on the VLAN 10 and 20 SVIs on **both** cores.
- [x] Check: PC1–PC4 get addresses from the right subnet with the virtual IP as their gateway.
- Note: the lab's Ubuntu image is the desktop build. For a telnet (serial) console, give the server nodes a copy with `console=ttyS0` on the kernel line, a serial getty and `multi-user.target` as the default, and set the node's console to telnet.
- [ ] Explore: with two relays, how many DISCOVERs reach the server? How does the server pick the subnet (giaddr)?

### Step 2.8. IPv6 (dual stack)
- [ ] An IPv6 /64 per HQ VLAN from your HQ /48, plus /127 or /64 on VLAN 900 and IPv6 loopbacks.
- [ ] IPv6 unicast routing on both cores.
- [ ] HSRP version 2 for IPv6 on VLANs 10 and 20 (link-local virtual address).
- [ ] OSPFv3 area 0 on the same links as OSPFv2.
- [ ] Hosts get addresses by SLAAC. Write down the difference between SLAAC, stateless DHCPv6 and stateful DHCPv6, and what the RA flags do.
- [ ] Check: OSPFv3 neighbours FULL, each core has every IPv6 prefix, PC1 pings the IPv6 virtual gateway.
- [ ] Write down how OSPFv3 differs from OSPFv2 (runs per link, uses link-local addresses, new LSA types).

### Step 2.9. Save
- [ ] Save both cores and both access switches.

**Done when:** every PC gets DHCP, reaches its gateway over IPv4 and IPv6, the ACLs pass the allowed tests and block the rest, and HSRP failover works in both directions.
