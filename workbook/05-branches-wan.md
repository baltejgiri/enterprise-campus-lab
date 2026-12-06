# Phase 5. Branches and WAN

**ENCOR:** 2.2 Data path virtualization: VRF, GRE and IPsec tunnels. 3.2 Layer 3: EIGRP vs OSPF, redistribution
**Fortinet FCP:** route-based IPsec VPN, NAT traversal, dynamic routing over IPsec
**Fortinet NOC:** IKE debugging, tunnel troubleshooting
**Devices:** FGT-BR, NAT-R, PC5 (Branch 1). BR2-R, BR2-SW, PC6, PC7 (Branch 2). FGT-HQ, EDGE-R1

FGT-BR needs its own trial licence (second FortiCare account). Check FGT-HQ's policy budget before Step 5.3.

Status (2026-12-06): both branches built and tested. PC5 and PC6 reach HQ, SRV-DMZ, the internet and each other (through HQ). PC7 (GUEST) reaches only the internet. The troubleshooting drills are still open.

---

## Branch 1: FortiGate IPsec behind carrier NAT

### Step 5.1. Branch 1 LAN and NAT
- [x] Branch 1 LAN from 10.20.0.0/16, FGT-BR as its gateway, PC5 on it.
- [x] NAT-R in front of FGT-BR: FGT-BR's WAN uses a private address, NAT-R translates it to a public one toward the ISP (this is the "carrier NAT"). IOS NAT overload with an inside and outside interface.
- [ ] Check: FGT-BR reaches INET-SRV through NAT-R, and NAT-R's translation table shows it.

### Step 5.2. Route-based IPsec FGT-BR ↔ FGT-HQ
- [x] Phase 1: IKEv2, the proposals you choose (within the trial's low-encryption limit), pre-shared key, dead peer detection.
- [x] Phase 2: selectors you choose (wide 0.0.0.0/0 is common for route-based).
- [x] Tunnel interface addresses from 10.255.0.0/16 so you can run a routing protocol over it.
- [x] Check: both phases up. The tunnel shows NAT traversal (UDP 4500), because FGT-BR is behind NAT-R.
- [ ] Explain in your journal why NAT-T is needed (ESP has no ports) and why the HQ side should not initiate.

### Step 5.3. Routing and policy over the tunnel
- [x] OSPF (or BGP) over the tunnel interface. Branch 1 learns HQ's summary, HQ learns 10.20.0.0/16.
- [x] Policies both ways between the tunnel and the LAN. On FGT-HQ, fit this into your budget (one policy can cover several interfaces).
- [ ] Check: PC5 pings PC1 and SRV-INT. Traceroute shows the tunnel.

### Step 5.4. IPsec troubleshooting drills
Break each one, collect the evidence (IKE debug, tunnel list, logs), fix it, write a ticket.
- [ ] Pre-shared key mismatch.
- [ ] Phase 1 proposal mismatch.
- [ ] Phase 2 selector mismatch.
- [ ] Missing policy on one side (tunnel up, traffic dropped).
- [ ] Missing route on one side (traffic leaves the wrong way).
- [ ] UDP 4500 blocked on NAT-R.

---

## Branch 2: Cisco GRE over IPsec, EIGRP, VRF-lite

### Step 5.5. Branch 2 LAN
- [x] Branch 2 LAN from 10.30.0.0/16: two VLANs on BR2-SW (CORP and GUEST), router-on-a-stick on BR2-R.
- [x] PC6 in CORP, PC7 in GUEST.
- [x] BR2-R's internet link to an ISP, with a "public" address.
- [x] Check: PC6 and PC7 reach their gateways.

### Step 5.6. GRE tunnel BR2-R ↔ EDGE-R1
- [x] GRE tunnel between BR2-R and EDGE-R1 using their public addresses, tunnel addresses from 10.255.0.0/16.
- [x] Check: the tunnel is up and both ends ping across it.
- [ ] Explore: recursive routing. Advertise the tunnel destination through the tunnel and watch it flap. Write down why, then fix it.

### Step 5.7. Protect the GRE tunnel with IPsec
- [x] An IPsec profile applied to the tunnel (GRE over IPsec). Transport mode is fine here: why?
- [ ] Check: the IKE and IPsec SAs are up, and encrypt/decrypt counters rise when PC6 pings HQ.
- [ ] Note the MTU and MSS impact of GRE plus ESP and fix fragmentation (tunnel MTU, TCP MSS adjust).

### Step 5.8. EIGRP and redistribution
- [x] EIGRP (named mode) over the tunnel and Branch 2's LAN.
- [ ] Check: neighbours up, the successor and feasible successor for a route, the topology table. Write down the feasibility condition.
- [x] On EDGE-R1, redistribute EIGRP ↔ OSPF so HQ and Branch 2 learn each other.
- [x] Tag routes when redistributing and filter on the tag the other way to stop loops (EDGE-R2 joining later would create two redistribution points).
- [ ] Summarise Branch 2 as 10.30.0.0/16 into OSPF.
- [x] Check: PC6 reaches PC1 and SRV-INT. The cores see the Branch 2 summary as an external route.
- [ ] Write down EIGRP vs OSPF: metric, convergence, design, administrative distance (internal and external).

### Step 5.9. VRF-lite at Branch 2
- [x] Two VRFs on BR2-R: CORP and GUEST. Put each LAN subinterface in its VRF.
- [x] GUEST reaches only the internet. CORP reaches HQ through the tunnel.
- [ ] Check: the global table, the CORP table and the GUEST table each hold only what they should. PC7 can't reach HQ. PC6 can.
- [ ] Explore: give both VRFs the same overlapping subnet temporarily. It still works. Why?

**Done when:** both branches reach HQ and each other's routes are summarised, redistribution has no loops, and you've written a ticket for every IPsec drill.
