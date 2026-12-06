# Phase 3. FortiGate HQ edge

**ENCOR:** 5.5 Network security design (next-generation firewall)
**Fortinet FCP:** interfaces, administration, firewall policies, NAT, VIPs, OSPF, logging, diagnostics
**Fortinet NOC:** debug flow, packet sniffer, session table, reading logs
**Devices:** FGT-HQ, CORE-SW1, Client-1, SRV-DMZ

Keep the trial limits in mind: three interfaces (port1–port3), and policies and routes may be capped too. Check your Phase 0 budget before every new policy.

---

### Step 3.1. Interfaces (3-port design)
- [x] In EVE-NG, move SRV-DMZ to FGT-HQ port3 (the old port4 link is gone under the licence).
- [ ] port1: WAN, toward the edge routers (addressed in Phase 4).
- [x] port2: INSIDE, 10.255.10.1/30 to CORE-SW1. No VLAN interfaces for 10, 20, 30, 99 on the FortiGate.
- [x] port3: DMZ, gateway 10.10.1.193 for 10.10.1.192/28 (SRV-DMZ).
- [x] An INSIDE zone holding port2, so policies don't change if a second uplink is added later.
- [x] Clear aliases and roles on each port (WAN, LAN, DMZ).
- [x] Bring up CORE-SW1 Gi0/0. CORE-SW2 Gi0/0 stays shut.
- [x] Check: the FortiGate pings CORE-SW1 across the /30, and SRV-DMZ pings port3.

### Step 3.2. Admin hardening
- [ ] Admin access (HTTPS, SSH, ping) on port2 only. Ping only on port3. Nothing on port1.
- [ ] Trusted hosts on the admin account, limited to the MGMT subnet.
- [ ] A second admin with a read-only admin profile, for "NOC tier 1".
- [ ] Change the admin HTTPS port, set an idle timeout, a pre-login banner and a strong password policy.
- [ ] Check: login works from Client-1 and fails from PC1 (and from where does the failure show up in the logs?).

### Step 3.3. OSPF on the FortiGate
- [x] Router ID 10.255.255.3. Area 0 on port2, point-to-point. port3 (DMZ) passive, its subnet advertised.
- [x] Check: FULL neighbour with CORE-SW1. CORE-SW2 sees the FortiGate's routes through CORE-SW1 over VLAN 900.
- [x] Check: every HQ VLAN is in the FortiGate's routing table via port2, and both cores have a route to the DMZ.
- [ ] Failover: shut CORE-SW1 Gi0/0 while PC2 (VLAN 20, gateway on CORE-SW2) pings the DMZ. What stops working, and what keeps working inside the campus? Bring it back.
- [ ] Write down what a second uplink would add, and why the trial forces one. Sketch the shared transit VLAN alternative (both cores and the FortiGate on one segment, DR/BDR).
- [ ] Check: no static routes for HQ on the FortiGate.
- [ ] Check with the FortiOS routing commands: routing table, OSPF neighbours, OSPF database.
- [x] Advertise the DMZ subnet into OSPF and confirm the cores learn it.

### Step 3.4. Client-1 reaches the GUI
- [ ] Client-1 in MGMT, gateway 10.10.1.161.
- [ ] From Client-1, open the FortiGate GUI on port2 in a browser.
- [ ] From Client-1, SSH to every switch.
- [ ] Check: the same tests fail from PC1.

### Step 3.5. Objects
- [ ] An address object per HQ subnet, plus one for the HQ /16 and one for SRV-DMZ.
- [ ] Address groups where they save policy entries.
- [ ] Service objects and groups for what the DMZ server offers.

### Step 3.6. Policies (north-south)
- [ ] Budget check: list every policy you'll need through Phase 5 and the slot each takes.
- [ ] INSIDE → DMZ: only the services you named.
- [ ] DMZ → INSIDE: nothing (implicit deny).
- [ ] Log all sessions on every policy you create.
- [ ] Check: every allowed and denied pair shows in the forward-traffic log.
- [ ] Note: PC1 → SRV-INT never reaches the FortiGate now. Prove it with debug flow while PC1 pings SRV-INT. That's the trade-off of gateways on the core.

### Step 3.7. Troubleshooting toolkit (NOC skills)
Do each of these on purpose, and save the output in your journal.
- [ ] Debug flow: trace an allowed and a denied flow. Find the policy ID that matched (or "denied by forward policy check").
- [ ] Packet sniffer: capture PC1 → SRV-DMZ at verbosity 4 on both ports. See the packet enter one interface and leave the other.
- [ ] Session table: filter for PC1's session. Read the fields: proto state, policy ID, NAT, expiry, interfaces.
- [ ] Clear one session and watch the effect.
- [ ] System health: CPU, memory and conserve mode commands. What's conserve mode and what triggers it?
- [ ] Write the FortiGate packet flow from memory (ingress, DoS, IP integrity, IPsec, DNAT/VIP, routing, policy lookup, session helpers, UTM, SNAT, egress) and check it against the Fortinet docs.

### Step 3.8. Config management
- [ ] Back up the config from the GUI and the CLI.
- [ ] Set up revision history (config revisions on save).
- [ ] Write down the firmware upgrade path rule (why you can't jump from any version to any version) and where the upgrade path tool is.

**Done when:** Client-1 manages everything, inside → DMZ follows policy, and you can explain a flow using debug flow, the sniffer and the session table without notes.
