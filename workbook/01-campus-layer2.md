# Phase 1. Campus Layer 2

**ENCOR:** 3.1 Layer 2: 802.1Q trunking (static and dynamic), EtherChannel (LACP, PAgP, static), RSTP and MST, Root Guard, BPDU Guard
**Devices:** CORE-SW1, CORE-SW2, ACC-SW1, ACC-SW2

Status: Steps 1.1–1.5 and the MST build (1.6) were checked on 2026-12-04. MST break-it exercises are next.

---

### Step 1.1. Baseline every switch
Plan it first in [planning/baseline-config-planner.xlsx](../planning/baseline-config-planner.xlsx): write every command and its verify command before you touch the CLI, then track each switch.

- [x] Hostname, no DNS lookup, login banner.
- [x] Local admin user, enable secret, SSH version 2 only (tested from Client-1 in Phase 3).
- Note: the IOSv-L2 image has no `security passwords min-length`. Mark it N/A in the planner. Production Catalyst switches have it, and Phase 7 moves password policy to AAA.
- [x] Check: the prompt shows the right name and Telnet is refused.

### Step 1.2. VLANs
- [x] VLANs 10, 20, 30, 40, 99, 998, 999 with names on all four switches.
- [x] VLAN 900 CORE-TRANSIT on the cores only.
- [x] VTP transparent everywhere.
- [ ] Write down what VTP server/client mode would have done here, and what a higher revision number can do to a network.
- [x] Check: the VLAN list matches the design on every switch.

### Step 1.3. Core-to-core EtherChannel
- [x] Bundle the two core-to-core links with LACP (Po1).
- [x] Po1 is an explicit trunk: native 999, allowed 10, 20, 30, 99, 900.
- [x] Check: Po1 is up and in use, both members bundled.
- [x] Test: shut one member link, confirm Po1 stays up and nothing drops, bring it back.
- [ ] Explore: what happens if one side is LACP active and the other passive? Both passive? One side PAgP? Write down each result, then restore.
- [ ] Explore: change the load-balancing method and note which hash fields it uses.

### Step 1.4. Trunks to the access switches
- [x] Every core ↔ access trunk: explicit trunk mode, DTP off, native 999, allowed 10, 20, 99, a description.
- [x] 40 and 998 on no trunk.
- [x] Both ends of each trunk carry the same list.
- [ ] Explore (on a spare link or temporarily): dynamic auto + dynamic auto, dynamic desirable + auto. Which pairs form a trunk? Why is DTP off in production?
- [ ] Explore: create a native VLAN mismatch on one trunk, read the CDP message, fix it.

### Step 1.5. Management SVIs
- [x] VLAN 99 SVIs: CORE-SW1 .162, CORE-SW2 .163, ACC-SW1 .164, ACC-SW2 .165.
- [x] Access switches: IP routing off, default gateway 10.10.1.161.
- [x] Check: every switch pings the other three.
- [x] Saved on all four.

### Step 1.6. MST
Plan it first in [planning/mst-planner.xlsx](../planning/mst-planner.xlsx): pick the priorities, predict every port role per instance, write your commands, and log the break-it experiments.

- [x] MST on all four switches with an identical region: name `KRL-HQ`, revision 1.
- [x] Instance 1 = VLANs 10, 99. Instance 2 = VLANs 20, 30. Everything else stays in instance 0.
- [x] CORE-SW1: primary root for instances 0 and 1, secondary for 2. CORE-SW2: primary for 2, secondary for 0 and 1.
- [x] Check: all four show the same region name, revision and mapping (compare the region digest).
- [x] Check: each instance's root is the switch you planned.
- [x] Check: on each access switch, which uplink forwards instance 1 and which forwards instance 2? Does it match your Phase 0 diagram?
- [ ] Break it: change the revision on ACC-SW2 only. What does ACC-SW2 see as its region and root now? Which ports are boundary ports? Put it back.
- [ ] Break it: map VLAN 20 into instance 1 on one core only. What happens? Put it back.
- [ ] Write down how MST differs from Rapid PVST+ (BPDUs per instance vs per VLAN, CPU load, interaction at a region boundary).

### Step 1.7. STP protection
- [ ] Root Guard on the core ports that face the access switches.
- [ ] Test Root Guard: give ACC-SW2 a better priority for instance 1. What state does the core port go into? Restore.
- [ ] Every host port (added in Step 1.8): PortFast and BPDU Guard.
- [ ] Test BPDU Guard on a spare port: what state does it go into, and how do you recover (manually and with errdisable recovery)?
- [ ] Optional: Loop Guard on the uplinks. Write down when you'd use it instead of Root Guard.

### Step 1.8. Access ports
- [ ] ACC-SW1: PC1 in USERS, PC2 in STAFF, Client-1 in MGMT.
- [ ] ACC-SW2: PC3 in USERS, PC4 in STAFF.
- [ ] CORE-SW1: SRV-INT in VLAN 30.
- [ ] Every host port: access mode, PortFast, BPDU Guard, a description.
- [ ] Every unused port: shut and in VLAN 998.
- [ ] Check: each port's VLAN matches your port table.

**Done when:** spanning tree, trunks and Po1 match the design on all four switches, the break-it exercises are written up, and everything is saved.
