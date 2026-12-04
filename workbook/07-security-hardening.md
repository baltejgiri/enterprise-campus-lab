# Phase 7. Security hardening

**ENCOR:** 5.1 Device access control: lines, local users, AAA (authentication, authorization, accounting). 5.2 Infrastructure security: ACLs, CoPP. 5.5 Security design: 802.1X, MAB, WebAuth, TrustSec, MACsec, endpoint security
**Fortinet FCP:** admin profiles, remote (RADIUS) admin authentication
**Devices:** all, with SRV-INT as the AAA server

Keep a local fallback login on every device before you turn on AAA, and keep a console session open while you test. Locking yourself out is a lesson too, but a slow one.

---

### Step 7.1. AAA server
- [ ] SRV-INT runs a TACACS+ server and a RADIUS server (FreeRADIUS, for example).
- [ ] Users: a network admin (full), a NOC operator (read-only), and a test user with no rights.

### Step 7.2. TACACS+ for the Cisco devices
- [ ] AAA new-model, a TACACS+ server group, login authentication with local fallback.
- [ ] Exec and command authorization: the NOC operator can run show commands only.
- [ ] Command accounting to the server.
- [ ] Check: the admin logs in with full rights, the operator can't enter config mode, the server's accounting log shows each command.
- [ ] Test the fallback: stop the TACACS+ service and log in with the local user.
- [ ] Write down TACACS+ vs RADIUS (TCP vs UDP, what's encrypted, authorization separate or combined).

### Step 7.3. RADIUS admin login on the FortiGate
- [ ] FortiGate RADIUS server object pointing at SRV-INT.
- [ ] A remote admin group mapped to an admin profile.
- [ ] Check: the RADIUS admin logs in with the right profile. Local admin still works when RADIUS is down.

### Step 7.4. Management plane
- [ ] VTY lines: SSH only, an ACL allowing only MGMT, exec timeout, login block-for after failed attempts.
- [ ] Console: exec timeout and login.
- [ ] Turn off services you don't use (HTTP server, unused small servers, CDP on user ports, IP source routing).
- [ ] Password encryption and type 8 or 9 secrets.
- [ ] Check: SSH from PC1 is refused, from Client-1 it works.

### Step 7.5. CoPP
- [ ] Classify control-plane traffic on EDGE-R1: routing protocols, management, ICMP, everything else.
- [ ] Police ICMP to a low rate and allow routing and management.
- [ ] Check: flood pings at EDGE-R1 and watch the policer drop them while OSPF and BGP stay up.
- [ ] Write down what CoPP protects (the route processor) and why routing protocols must be in a protected class.

### Step 7.6. Layer 2 security (access switches)
Turn these on after DHCP works, then retest DHCP.
- [ ] DHCP snooping on the user VLANs, only the uplinks trusted.
- [ ] Dynamic ARP Inspection on the user VLANs.
- [ ] IP Source Guard on one user port.
- [ ] Port security: limit MACs per user port, choose the violation mode.
- [ ] Storm control on user ports.
- [ ] Check: a rogue DHCP server on a user port is dropped. A spoofed ARP is dropped. A third MAC on a port triggers the violation action.

### Step 7.7. Optional: 802.1X
- [ ] 802.1X on one ACC-SW1 port with RADIUS on SRV-INT. Use a Linux client with a supplicant (VPCS can't do 802.1X).
- [ ] MAB as the fallback for a device without a supplicant.
- [ ] Check: the authenticated user lands in the right VLAN, an unknown device doesn't.
- [ ] Write down 802.1X vs MAB vs WebAuth, and what dynamic VLAN assignment needs from RADIUS.

### Step 7.8. Theory (no lab)
- [ ] TrustSec: security group tags instead of IP-based ACLs.
- [ ] MACsec: hop-by-hop Layer 2 encryption, where it's used.
- [ ] Endpoint security and threat defence: where a next-generation firewall, IPS and endpoint agents fit.
- [ ] REST API security: tokens, HTTPS, least privilege (ENCOR 5.3).

**Done when:** every device uses central AAA with a working fallback, management is only reachable from MGMT, CoPP survives a ping flood, and the Layer 2 attacks are blocked.
