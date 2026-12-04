# Phase 6. IP services and assurance

**ENCOR:** 3.4 IP services: NTP, NAT/PAT, multicast (PIM-SM, IGMP, RPF, SSM). 1.5 QoS components. 4 Network assurance: debugs, conditional debugs, ping, traceroute, SNMP, syslog, Flexible NetFlow, SPAN/RSPAN/ERSPAN, IP SLA
**Fortinet:** log settings, syslog and SNMP from the FortiGate, reading logs
**Devices:** all, with SRV-INT as the collector

Some features may not be supported on the switch image (vIOS-L2). If a command is refused, do that part on an IOSv router instead and note it.

---

### Step 6.1. NTP
- [ ] EDGE-R1 is the HQ NTP master (or sync to INET-SRV as the "internet" time source). Everything else syncs to it.
- [ ] NTP authentication.
- [ ] FortiGate and SRV-INT use the same source.
- [ ] Check: every device is synchronised at the stratum you expect. Write down why time matters for logs, certificates and IPsec.

### Step 6.2. Syslog
- [ ] SRV-INT runs a syslog server (rsyslog or similar), one file per device.
- [ ] Every Cisco device logs to it with timestamps (msec), a source interface in MGMT and the right severity level.
- [ ] FGT-HQ sends logs to SRV-INT too.
- [ ] Check: shut and no shut an interface. The message arrives on SRV-INT with the right timestamp.
- [ ] Write down the eight severity levels from memory.

### Step 6.3. SNMPv3
- [ ] SNMPv3 with authPriv on the cores, edge routers and FGT-HQ. Restrict it to SRV-INT with an ACL or trusted host.
- [ ] Traps to SRV-INT for link up/down and config changes.
- [ ] Check: an SNMP walk from SRV-INT works with the v3 credentials and fails without them.
- [ ] Write down v2c vs v3 (community string vs user, auth, priv).

### Step 6.4. Flexible NetFlow
- [ ] Flow record, exporter (to SRV-INT) and monitor on EDGE-R1's inside interface.
- [ ] A NetFlow collector on SRV-INT (nfdump/nfcapd or similar).
- [ ] Check: the cache on EDGE-R1 shows PC1's flows to INET-SRV. The collector receives them.
- [ ] Find the top talker from the collector data.

### Step 6.5. SPAN
- [ ] Local SPAN on ACC-SW1: mirror PC1's port to a spare port where a Linux node runs a packet capture.
- [ ] Check: you see PC1's traffic in the capture.
- [ ] Write down RSPAN (a remote VLAN across trunks) and ERSPAN (GRE across Layer 3) and when you'd use each. Try RSPAN if the image allows.

### Step 6.6. Ping, traceroute and debugs
- [ ] Extended ping with a source interface, size and DF bit. Find the path MTU across the Branch 2 tunnel.
- [ ] Traceroute from PC1 to INET-SRV. Explain each hop.
- [ ] Conditional debugging: limit a debug to one interface or one IP (ACL-based debug) so it's safe on a busy box. Debug OSPF adjacency on one interface only.
- [ ] Write down why `debug all` is dangerous and how you'd stop a runaway debug.

### Step 6.7. IOS NAT
- [ ] NAT-R already does overload (Phase 5). Add a static NAT for a test host and a static PAT (port forward).
- [ ] Check: the translation table shows the entries and their timers.
- [ ] Write down inside local, inside global, outside local, outside global with an example from your lab.

### Step 6.8. QoS
- [ ] Classify on EDGE-R1: voice (EF), business apps (AF31), default, scavenger (CS1).
- [ ] Mark at the trust boundary. Write down where the trust boundary is in this campus and why.
- [ ] Shape EDGE-R1's ISP link to a lower rate, then queue under it: priority queue for EF, bandwidth for AF31, police scavenger.
- [ ] Check: policy-map counters rise for each class. Generate traffic that matches each class to prove it.
- [ ] Write down policing vs shaping, and the QoS models: best effort, IntServ, DiffServ.

### Step 6.9. Multicast
- [ ] Multicast routing on the cores (or on the routers if the switch image refuses it).
- [ ] PIM sparse mode on the multicast path, the RP on CORE-SW1's loopback (static RP first, then try auto-RP or BSR).
- [ ] SRV-INT as the source, a Linux host (or Client-1) as the receiver joining with IGMP.
- [ ] Check: the mroute table shows (*,G) and (S,G), the RPF interface is the one you expect, the receiver gets the stream.
- [ ] Break it: make the unicast path and the multicast path disagree. Watch the RPF check fail.
- [ ] Write down IGMPv2 vs v3, SSM (no RP), and what IGMP snooping does on the access switches.

### Step 6.10. FortiGate logging
- [ ] Log settings: local disk or memory, plus syslog to SRV-INT.
- [ ] Find in the logs: a denied session, an admin login failure, an IPsec tunnel going down, a config change.
- [ ] Check: you can find each event both on the FortiGate and on SRV-INT.

**Done when:** time, logs, SNMP, flows and captures all land on SRV-INT, QoS counters prove the classes, and multicast reaches the receiver.
