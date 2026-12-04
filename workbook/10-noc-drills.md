# Phase 10. NOC drills and interview prep

**ENCOR:** full blueprint review
**Fortinet NOC:** ticket-style troubleshooting, log reading, escalation, shift handover

A study partner (or a script) breaks one thing at a time without telling you what. You find it, fix it, and write a ticket using [journal/TICKET-TEMPLATE.md](../journal/TICKET-TEMPLATE.md). Time each one.

---

### Step 10.1. Fault drills
Each line is a symptom, as a user would report it. Don't look at the config first: start from the symptom.

| # | Reported symptom | Area |
|---|---|---|
| 1 | "PC3 can't get an address" | DHCP relay, snooping, trunk VLANs |
| 2 | "Users in VLAN 20 are slow, everything goes through the other core" | MST root vs HSRP active |
| 3 | "PC1 can reach servers but not the internet" | default route, OSPF, FortiGate policy or NAT |
| 4 | "The website on SRV-DMZ is down from outside" | VIP, policy, routing back |
| 5 | "Branch 1 can't reach HQ" | IPsec phase 1/2, NAT-T, routes, policy |
| 6 | "Branch 2 lost HQ after a change" | GRE recursion, EIGRP, redistribution |
| 7 | "One access switch keeps flapping" | STP, region mismatch, BPDU Guard |
| 8 | "Can't SSH to CORE-SW2" | VTY ACL, AAA server down, routing |
| 9 | "Internet failover didn't happen" | IP SLA, tracking, BGP |
| 10 | "OSPF neighbour stuck" | timers, MTU, area, authentication |
| 11 | "Logs stopped arriving" | NTP, syslog source, ACL |
| 12 | "Port shows err-disabled" | BPDU Guard, port security, storm control |
| 13 | "FortiGate GUI is slow and some sessions drop" | conserve mode, session table |
| 14 | "Users in Branch 2 GUEST can reach HQ" | VRF leak, route leaking |

- [ ] Do every drill at least once. Write a ticket each time.
- [ ] Redo the ones that took longest until each is under 15 minutes.

### Step 10.2. Log analysis
- [ ] Given only SRV-INT's syslog for a time window, reconstruct what happened (link down, OSPF change, HSRP change).
- [ ] Given a FortiGate forward-traffic log export, answer: which policy dropped the most, which source talks most, what was denied from the internet.
- [ ] Given an IKE debug, say which phase failed and why.

### Step 10.3. Final test plan

| Test | Expected | Pass |
|---|---|---|
| PC1 and PC2 get DHCP | right subnet, virtual IP as gateway | |
| Client-1 manages the FortiGate and every switch | works | |
| PC1 opens the FortiGate GUI or a switch | blocked | |
| PC1 → SRV-INT on an allowed port | works | |
| PC1 → SRV-INT on any other port | denied, ACL counter rises | |
| CORE-SW1 reload | gateway fails over, time recorded | |
| One Po1 member down | no outage | |
| One FortiGate uplink down | OSPF moves traffic to the other core, sessions survive | |
| MST roots | match HSRP active | |
| PC1 → INET-SRV | works with NAT, logged | |
| REMOTE-PC → SRV-DMZ service via VIP | works, nothing else reachable | |
| ISP1 down | traffic moves to ISP2 | |
| PC5 (Branch 1) → PC1 | works over IPsec | |
| PC6 (Branch 2 CORP) → SRV-INT | works over GRE/IPsec | |
| PC7 (Branch 2 GUEST) → HQ | blocked | |
| Rogue DHCP on a user port | dropped | |
| NOC operator login | show only | |
| AAA server down | local fallback works | |
| Config backup script | every device backed up | |

### Step 10.4. Interview prep (answer in your own words in the journal)
- [ ] Walk through what happens when PC1 opens a website on the internet, from ARP to the return packet, naming every device and table.
- [ ] Explain the FortiGate packet flow and where debug flow shows each stage.
- [ ] A user says "the internet is down". What are your first five checks, in order?
- [ ] Explain session table fields on a FortiGate.
- [ ] IPsec phase 1 vs phase 2, IKEv1 vs IKEv2, what NAT-T does.
- [ ] OSPF neighbour states and what being stuck in each one means.
- [ ] BGP states and best-path selection.
- [ ] HSRP vs VRRP vs GLBP.
- [ ] MST vs Rapid PVST+.
- [ ] When do you escalate, and what goes in the escalation note?
- [ ] Write a shift handover for an incident that isn't finished.

### Step 10.5. Portfolio
- [ ] Final Layer 2 and Layer 3 diagrams in `docs/`.
- [ ] Sanitised configs (no secrets) in `configs/`.
- [ ] Your scripts and playbooks in `automation/`.
- [ ] The best five tickets in `journal/`.
- [ ] Update the README progress table.

**Done when:** every drill is under 15 minutes, the final test plan passes, and the portfolio is pushed.
