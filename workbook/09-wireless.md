# Phase 9. Wireless

**ENCOR:** 1.2 WLAN deployment models (centralised, distributed, controller-less, cloud, remote branch). 3.3 Wireless: RF concepts, AP modes and antennas, AP discovery and join, roaming, troubleshooting from the GUI. 5.4 Wireless security: EAP, WebAuth, PSK
**Device:** Catalyst 9800-CL wireless controller VM

The lab has no Cisco AP, so APs can't join. You build the full controller config and study the parts that need an AP.

---

### Step 9.1. Controller setup
- [ ] Deploy the 9800-CL, run the day-0 wizard, management interface in a lab MGMT subnet.
- [ ] NTP, syslog and SNMP to SRV-INT (if reachable from where the WLC runs).
- [ ] Check: GUI and SSH work.

### Step 9.2. The tag model
- [ ] WLAN profiles: KRL-CORP (802.1X), KRL-STAFF (WPA2/WPA3 PSK), KRL-GUEST (open with WebAuth).
- [ ] Policy profiles mapping each WLAN to a VLAN (10, 20, a guest VLAN).
- [ ] A policy tag joining WLANs to policy profiles.
- [ ] A site tag (local mode vs FlexConnect) and an AP join profile.
- [ ] An RF tag with 2.4 GHz and 5 GHz profiles.
- [ ] Write down how a real AP would get its tags (static, location, filter).

### Step 9.3. Wireless security
- [ ] KRL-CORP: WPA2/WPA3 Enterprise with RADIUS on SRV-INT. Write down the EAP methods (PEAP, EAP-TLS) and what each needs.
- [ ] KRL-STAFF: PSK. Write down WPA2-PSK vs WPA3-SAE.
- [ ] KRL-GUEST: local WebAuth with a guest user.

### Step 9.4. AP discovery and join (theory)
- [ ] Write the join process: DHCP option 43, DNS (CISCO-CAPWAP-CONTROLLER), broadcast, primed controller. CAPWAP control and data ports.
- [ ] AP modes: local, FlexConnect, monitor, sniffer, SE-Connect, bridge. One use case each.
- [ ] Antennas: omni vs directional, gain, polarisation.

### Step 9.5. RF and roaming (theory)
- [ ] RF: dBm and mW, RSSI, SNR, noise, interference, 2.4 vs 5 vs 6 GHz, non-overlapping channels, channel width.
- [ ] Roaming: intra-controller, Layer 2 inter-controller, Layer 3 inter-controller (anchor and foreign). What mobility groups do.
- [ ] Fast roaming: 802.11r, OKC, and why they matter for voice.

### Step 9.6. Troubleshooting from the GUI
- [ ] Find where the GUI shows: client state, AP join failures, radio stats, and the RADIUS result for a client.
- [ ] Write a troubleshooting order for "client can't connect to KRL-CORP".

**Done when:** every WLAN and tag is built, and you can explain the AP join, roaming and each security method without notes.
