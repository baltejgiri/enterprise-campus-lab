# Network diagrams (text versions)

The main diagrams are the draw.io file and its PDF/PNG exports in [../diagrams/](../diagrams/). These Mermaid versions are quick text copies of the same three views. Interface names match the EVE-NG lab cabling.

Addressing and roles are in [design.md](design.md).

## 1. Physical topology

Solid lines are cables. Thick line is the LACP port-channel. Dotted lines are VPN tunnels (logical).

```mermaid
flowchart TB
    subgraph NET["Simulated internet"]
        direction LR
        ISP1["ISP1"]
        ISP2["ISP2"]
        ILAN(["Internet-LAN"])
        INETSRV["INET-SRV"]
        REMOTEPC["REMOTE-PC"]
    end

    subgraph EDGE["HQ edge"]
        direction LR
        EDGE1["EDGE-R1"]
        EDGE2["EDGE-R2"]
        TLAN(["Transit-LAN /29"])
        FGT["FGT-HQ<br/>FortiGate"]
        DMZ["SRV-DMZ<br/>VLAN 40 DMZ"]
    end

    subgraph HQ["HQ campus"]
        direction TB
        CORE1["CORE-SW1<br/>L3 core"]
        CORE2["CORE-SW2<br/>L3 core"]
        SRVINT["SRV-INT<br/>services, VLAN 30"]
        ACC1["ACC-SW1"]
        ACC2["ACC-SW2"]
        PC1["PC1<br/>VLAN 10"]
        PC2["PC2<br/>VLAN 20"]
        CL1["Client-1<br/>VLAN 99"]
        PC3["PC3<br/>VLAN 10"]
        PC4["PC4<br/>VLAN 20"]
    end

    subgraph BR1["Branch 1"]
        direction TB
        NATR["NAT-R<br/>carrier NAT"]
        FGTBR["FGT-BR<br/>FortiGate"]
        PC5["PC5"]
    end

    subgraph BR2["Branch 2"]
        direction TB
        BR2R["BR2-R<br/>VRF CORP / GUEST"]
        BR2SW["BR2-SW"]
        PC6["PC6<br/>CORP"]
        PC7["PC7<br/>GUEST"]
    end

    ISP1 ---|"Gi0/1 - Gi0/1"| ISP2
    ISP1 ---|"Gi0/2"| ILAN
    ILAN --- INETSRV
    ILAN --- REMOTEPC

    ISP1 ---|"Gi0/0 - Gi0/0"| EDGE1
    ISP2 ---|"Gi0/0 - Gi0/0"| EDGE2
    EDGE1 ---|"Gi0/2 - Gi0/2"| EDGE2
    EDGE1 ---|"Gi0/1"| TLAN
    EDGE2 ---|"Gi0/1"| TLAN
    TLAN ---|"port1"| FGT
    FGT ---|"port4"| DMZ

    FGT ---|"port2 - Gi0/0<br/>10.255.10.0/30"| CORE1
    FGT ---|"port3 - Gi0/0<br/>10.255.10.4/30"| CORE2
    CORE1 ===|"Po1 LACP<br/>Gi0/1 + Gi0/2"| CORE2
    CORE1 ---|"Gi1/1"| SRVINT
    CORE1 ---|"Gi0/3 - Gi0/0"| ACC1
    CORE2 ---|"Gi0/3 - Gi0/1"| ACC1
    CORE1 ---|"Gi1/0 - Gi0/0"| ACC2
    CORE2 ---|"Gi1/0 - Gi0/1"| ACC2
    ACC1 ---|"Gi0/2"| PC1
    ACC1 ---|"Gi0/3"| PC2
    ACC1 ---|"Gi1/0"| CL1
    ACC2 ---|"Gi0/2"| PC3
    ACC2 ---|"Gi0/3"| PC4

    ISP2 ---|"Gi0/2 - Gi0/0"| NATR
    NATR ---|"Gi0/1 - port1"| FGTBR
    FGTBR ---|"port2"| PC5

    ISP1 ---|"Gi0/3 - Gi0/0"| BR2R
    BR2R ---|"Gi0/1 - Gi0/0<br/>trunk"| BR2SW
    BR2SW ---|"Gi0/1"| PC6
    BR2SW ---|"Gi0/2"| PC7

    FGTBR -. "IPsec, NAT-T" .- FGT
    BR2R -. "GRE over IPsec" .- EDGE1
```

**Cabling notes**
- FGT-HQ has a routed uplink to each core (port2 to CORE-SW1, port3 to CORE-SW2). OSPF load-shares across both.
- SRV-DMZ is on FGT-HQ port4. This matches the EVE-NG cabling as it is.

## 2. HQ Layer 2: VLANs, trunks, MST, HSRP

```mermaid
flowchart TB
    CORE1["CORE-SW1<br/>MST root: inst 0, inst 1 (VLAN 10, 99)<br/>HSRP active: VLAN 10, 99"]
    CORE2["CORE-SW2<br/>MST root: inst 2 (VLAN 20, 30)<br/>HSRP active: VLAN 20, 30"]
    ACC1["ACC-SW1<br/>mgmt 10.10.1.164"]
    ACC2["ACC-SW2<br/>mgmt 10.10.1.165"]
    SRVINT["SRV-INT<br/>VLAN 30"]
    PC1["PC1 VLAN 10"]
    PC2["PC2 VLAN 20"]
    CL1["Client-1 VLAN 99"]
    PC3["PC3 VLAN 10"]
    PC4["PC4 VLAN 20"]

    CORE1 ===|"Po1 trunk: 10,20,30,99,900<br/>native 999"| CORE2
    CORE1 ---|"trunk 10,20,99"| ACC1
    CORE2 ---|"trunk 10,20,99"| ACC1
    CORE1 ---|"trunk 10,20,99"| ACC2
    CORE2 ---|"trunk 10,20,99"| ACC2
    CORE1 ---|"access 30"| SRVINT
    ACC1 ---|"access, PortFast, BPDU Guard"| PC1
    ACC1 --- PC2
    ACC1 --- CL1
    ACC2 --- PC3
    ACC2 --- PC4
```

- MST region `KRL-HQ`, revision 1, the same on all four switches.
- Each access switch forwards instance 1 (VLANs 10, 99) toward CORE-SW1 and instance 2 (VLANs 20, 30) toward CORE-SW2. The other uplink blocks for that instance, so both uplinks carry traffic.
- Every trunk: mode on, DTP off, native VLAN 999. Unused ports: shut, VLAN 998.
- Root Guard on the core ports facing the access switches.

| VLAN | Subnet | Gateway (HSRP VIP) |
|---|---|---|
| 10 USERS | 10.10.0.0/24 | 10.10.0.1 |
| 20 STAFF | 10.10.1.0/25 | 10.10.1.1 |
| 30 SERVERS | 10.10.1.128/27 | 10.10.1.129 |
| 99 MGMT | 10.10.1.160/27 | 10.10.1.161 |
| 900 CORE-TRANSIT | 10.255.10.8/30 | routed, cores only |
| FGT uplinks | 10.255.10.0/30, 10.255.10.4/30 | routed, one per core |

## 3. Layer 3: routing domains

```mermaid
flowchart LR
    subgraph ISPS["Internet: eBGP"]
        ISP1["ISP1<br/>own AS"]
        ISP2["ISP2<br/>own AS"]
    end

    subgraph HQAS["HQ AS (private)"]
        subgraph A0["OSPF area 0"]
            EDGE1["EDGE-R1<br/>ASBR"]
            EDGE2["EDGE-R2<br/>ASBR"]
            FGT["FGT-HQ<br/>ABR"]
        end
        subgraph A10["OSPF area 10 (area 0 until Phase 4.9)"]
            CORE1["CORE-SW1"]
            CORE2["CORE-SW2"]
        end
    end

    subgraph B1["Branch 1: 10.20.0.0/16"]
        FGTBR["FGT-BR"]
    end

    subgraph B2["Branch 2: EIGRP, 10.30.0.0/16"]
        BR2R["BR2-R<br/>VRF CORP + GUEST"]
    end

    ISP1 ---|"eBGP primary"| EDGE1
    ISP2 ---|"eBGP backup, prepend"| EDGE2
    EDGE1 ---|"iBGP"| EDGE2
    EDGE1 --- FGT
    EDGE2 --- FGT
    FGT ---|"10.255.10.0/30"| CORE1
    FGT ---|"10.255.10.4/30"| CORE2
    CORE1 ---|"VLAN 900"| CORE2
    FGTBR -. "IPsec + OSPF" .- FGT
    BR2R -. "GRE/IPsec + EIGRP<br/>redistributed at EDGE-R1" .- EDGE1
```

- The edge routers inject a default route into OSPF only while their BGP default is up (IP SLA tracked).
- FGT-HQ summarises HQ as 10.10.0.0/16 into area 0. EDGE-R1 summarises Branch 2 as 10.30.0.0/16 into OSPF, with route tags to stop redistribution loops.
- Only Branch 2's CORP VRF reaches HQ. GUEST goes to the internet only.
