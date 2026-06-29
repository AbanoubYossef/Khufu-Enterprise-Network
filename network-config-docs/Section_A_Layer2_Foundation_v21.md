# HORUS Project — UTCNBOGYOU Enterprise Network
> *An AI-Powered Enterprise Network Architecture with Protocol-Level Micro-Segmentation and XGBoost-Based Intrusion Detection*

---

# HORUS — UTCNBOGYOU Enterprise Network — Section A: Layer 2 Foundation

**Phases 1–5 · All 21 Switches · Each phase contains ONLY its own commands**

> **Separation rules:**
> - `switchport nonegotiate` → Phase 17 (DTP Disable)
> - `ip arp inspection trust` → Phase 21 (DAI)
> - `ip dhcp snooping trust` → Phase 20 (DHCP Snooping)
> - `spanning-tree portfast edge` / `bpduguard enable` → Phase 5 (STP)
> - `no cdp enable` / `no lldp` → Phase 19 (CDP/LLDP Hardening)
> - `switchport port-security` → Phase 18 (Port Security)

---

## Device Reference

| Device | Loopback0 | Role | OSPF Area |
|--------|-----------|------|-----------|
| CoreSW1 | 10.255.0.1 | Backbone + NTP Master | 0 |
| CoreSW2 | 10.255.0.2 | Backbone | 0 |
| DistSW1 | 10.255.0.3 | ABR B1+B2 | 0+1 |
| DistSW2 | 10.255.0.4 | ABR B1+B2 | 0+2 |
| DistSW3 | 10.255.0.5 | ABR B3+B4 | 0+3 |
| DistSW4 | 10.255.0.6 | ABR B3+B4 | 0+4 |
| SrvSW1 | 10.255.0.7 | ABR Server Zone | 0+5 |
| SrvSW2 | 10.255.0.8 | ABR Server Zone | 0+5 |
| SW-Security-Mgmt | — | L2 Security Zone | — |
| AccessSW1–12 | — | L2 Access | — |

---

# Phase 1 — VTP

> **Strategy:** DistSW1, DistSW3, and SW-Security-Mgmt were temporarily set as VTP Servers to propagate VLANs. Once all 21 switches had the database, all were switched back to Transparent.

### Step 1 — Temporary VTP Server (DistSW1, DistSW3, SW-Security-Mgmt)

```
conf t
vtp domain UTCNBOGYOU
vtp mode server
vtp password Ci$c0@UTCN123
end
```

### Step 2 — All other 18 switches as VTP Client

```
conf t
vtp domain UTCNBOGYOU
vtp mode client
vtp password Ci$c0@UTCN123
end
```

> After VLANs propagated (verify: `show vlan brief` on each switch), proceed to Step 3.

### Step 3 — Final: All 21 Switches → VTP Transparent

```
conf t
vtp mode transparent
end
write memory
```

> **Important:** In transparent mode, VLAN changes are local only. New VLANs must be manually added to each switch.

### Verification

```
show vtp status
! Mode: Transparent, Domain: UTCNBOGYOU

show vlan brief
! All 40 VLANs should be present
```

---

# Phase 2 — VLANs

VLANs were propagated via VTP. If recreating after a reset, use this complete database.

### All 21 Switches — Complete VLAN Database (40 VLANs)

```
conf t
! === Server VLANs ===
vlan 20
 name App-Servers
vlan 21
 name File-Servers
vlan 30
 name Database
vlan 40
 name Security-Systems
vlan 60
 name DMZ
vlan 61
 name VPN-Pool

! === Monitoring ===
vlan 100
 name RSPAN-IDS
 remote-span

! === Building 1 ===
vlan 110
 name General-Users-B1
vlan 111
 name Finance-B1
vlan 112
 name HR-B1
vlan 113
 name IT-Admin-B1
vlan 150
 name VoIP-B1
vlan 151
 name Guest-WiFi-B1
vlan 152
 name IoT-B1
vlan 199
 name Management-B1

! === Building 2 ===
vlan 210
 name General-Users-B2
vlan 211
 name Finance-B2
vlan 212
 name HR-B2
vlan 213
 name IT-Admin-B2
vlan 250
 name VoIP-B2
vlan 251
 name Guest-WiFi-B2
vlan 252
 name IoT-B2
vlan 299
 name Management-B2

! === Building 3 ===
vlan 310
 name General-Users-B3
vlan 311
 name Finance-B3
vlan 312
 name HR-B3
vlan 313
 name IT-Admin-B3
vlan 350
 name VoIP-B3
vlan 351
 name Guest-WiFi-B3
vlan 352
 name IoT-B3
vlan 399
 name Management-B3

! === Building 4 ===
vlan 410
 name General-Users-B4
vlan 411
 name Finance-B4
vlan 412
 name HR-B4
vlan 413
 name IT-Admin-B4
vlan 450
 name VoIP-B4
vlan 451
 name Guest-WiFi-B4
vlan 452
 name IoT-B4
vlan 499
 name Management-B4

! === Special ===
vlan 999
 name Blackhole

vlan dot1q tag native
end
```

---

# Phase 3 — Trunks, Access Ports, and Port-Channels

> **This phase ONLY:** Port-channels, trunk encapsulation/mode/allowed VLANs, access VLAN assignment, descriptions. Nothing else.

---

### CoreSW1 — Backbone · Lo0: 10.255.0.1 · 7 L3 Port-Channels

```
conf t
! Po1 -> CoreSW2 (4-link)
interface range e2/0-3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 1 mode active

! Po2 -> DistSW1
interface range e0/0-1
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 2 mode active

! Po3 -> DistSW2
interface range e0/2-3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 3 mode active

! Po4 -> DistSW3
interface range e1/0-1
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 4 mode active

! Po5 -> DistSW4
interface range e1/2-3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 5 mode active

! Po6 -> SrvSW1
interface range e3/0-1
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 6 mode active

! Po7 -> SrvSW2
interface range e3/2-3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 7 mode active
end
```

---

### CoreSW2 — Backbone · Lo0: 10.255.0.2 · 7 L3 Port-Channels

```
conf t
! Po1 -> CoreSW1 (4-link)
interface range e2/0-3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 1 mode active

! Po2 -> DistSW3
interface range e0/0-1
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 2 mode active

! Po3 -> DistSW4
interface range e0/2-3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 3 mode active

! Po4 -> DistSW1
interface range e1/0-1
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 4 mode active

! Po5 -> DistSW2
interface range e1/2-3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 5 mode active

! Po6 -> SrvSW2
interface range e3/0-1
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 6 mode active

! Po7 -> SrvSW1
interface range e3/2-3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 7 mode active
end
```

---

### DistSW1 — ABR B1+B2 · Lo0: 10.255.0.3 · B1 primary / B2 cross-connect

```
conf t
! Po1 -> CoreSW2
interface range e0/0-1
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 1 mode active
 spanning-tree guard loop

! Po2 -> CoreSW1
interface range e0/2-3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 2 mode active
 spanning-tree guard loop

! Po3 -> DistSW2 (inter-distribution)
interface e1/3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 3 mode active
interface e2/3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 3 mode active

! B2 Cross-Connect Trunks
! e1/0 -> AccSW4
interface e1/0
 switchport trunk allowed vlan 210-213,250-252,299,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e1/1 -> AccSW5
interface e1/1
 switchport trunk allowed vlan 210-213,250-252,299,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e1/2 -> AccSW6
interface e1/2
 switchport trunk allowed vlan 210-213,250-252,299,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! B1 Primary Trunks
! e2/0 -> AccSW1
interface e2/0
 switchport trunk allowed vlan 110-113,150-152,199,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e2/1 -> AccSW2
interface e2/1
 switchport trunk allowed vlan 110-113,150-152,199,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e2/2 -> AccSW3
interface e2/2
 switchport trunk allowed vlan 110-113,150-152,199,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk
end
```

---

### DistSW2 — ABR B1+B2 · Lo0: 10.255.0.4 · B2 primary / B1 cross-connect

```
conf t
! Po1 -> CoreSW1
interface range e0/0-1
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 1 mode active
 spanning-tree guard loop

! Po2 -> CoreSW2
interface range e0/2-3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 2 mode active
 spanning-tree guard loop

! Po3 -> DistSW1 (inter-distribution)
interface e1/3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 3 mode active
interface e2/3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 3 mode active

! B1 Cross-Connect Trunks
! e1/0 -> AccSW1
interface e1/0
 switchport trunk allowed vlan 110-113,150-152,199,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e1/1 -> AccSW2
interface e1/1
 switchport trunk allowed vlan 110-113,150-152,199,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e1/2 -> AccSW3
interface e1/2
 switchport trunk allowed vlan 110-113,150-152,199,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! B2 Primary Trunks
! e2/0 -> AccSW4
interface e2/0
 switchport trunk allowed vlan 210-213,250-252,299,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e2/1 -> AccSW5
interface e2/1
 switchport trunk allowed vlan 210-213,250-252,299,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e2/2 -> AccSW6
interface e2/2
 switchport trunk allowed vlan 210-213,250-252,299,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk
end
```

---

### DistSW3 — ABR B3+B4 · Lo0: 10.255.0.5 · B3 primary / B4 cross-connect

```
conf t
! Po1 -> CoreSW2
interface range e0/0-1
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 1 mode active
 spanning-tree guard loop

! Po2 -> CoreSW1
interface range e0/2-3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 2 mode active
 spanning-tree guard loop

! Po3 -> DistSW4 (inter-distribution)
interface e1/3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 3 mode active
interface e2/3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 3 mode active

! B4 Cross-Connect Trunks
! e1/0 -> AccSW10
interface e1/0
 switchport trunk allowed vlan 410-413,450-452,499,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e1/1 -> AccSW11
interface e1/1
 switchport trunk allowed vlan 410-413,450-452,499,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e1/2 -> AccSW12
interface e1/2
 switchport trunk allowed vlan 410-413,450-452,499,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! B3 Primary Trunks
! e2/0 -> AccSW7
interface e2/0
 switchport trunk allowed vlan 310-313,350-352,399,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e2/1 -> AccSW8
interface e2/1
 switchport trunk allowed vlan 310-313,350-352,399,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e2/2 -> AccSW9
interface e2/2
 switchport trunk allowed vlan 310-313,350-352,399,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk
end
```

---

### DistSW4 — ABR B3+B4 · Lo0: 10.255.0.6 · B4 primary / B3 cross-connect

```
conf t
! Po1 -> CoreSW2
interface range e0/0-1
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 1 mode active
 spanning-tree guard loop

! Po2 -> CoreSW1
interface range e0/2-3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 2 mode active
 spanning-tree guard loop

! Po3 -> DistSW3 (inter-distribution)
interface range e2/2-3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 3 mode active

! B3 Cross-Connect Trunks
! e1/0 -> AccSW7
interface e1/0
 switchport trunk allowed vlan 310-313,350-352,399,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e1/1 -> AccSW8
interface e1/1
 switchport trunk allowed vlan 310-313,350-352,399,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e1/2 -> AccSW9
interface e1/2
 switchport trunk allowed vlan 310-313,350-352,399,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! B4 Primary Trunks
! e1/3 -> AccSW12
interface e1/3
 switchport trunk allowed vlan 410-413,450-452,499,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e2/0 -> AccSW11
interface e2/0
 switchport trunk allowed vlan 410-413,450-452,499,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e2/1 -> AccSW10
interface e2/1
 switchport trunk allowed vlan 410-413,450-452,499,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk
end
```

---

### SrvSW1 — ABR Server Zone · Lo0: 10.255.0.7

```
conf t
! Po1 -> SrvSW2
interface range e1/0-1
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 1 mode active

! Po2 -> CoreSW1
interface range e0/0-1
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 2 mode active

! Po3 -> CoreSW2
interface range e0/2-3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 3 mode active

! e2/0 -> App-Server (10.20.0.10)
interface e2/0
 description App-Servers_APP-SERVER_10.20.0.10
 switchport access vlan 20
 switchport mode access

! e2/1 -> File-Server (10.21.0.10)
interface e2/1
 description File-Servers_FILE-SERVER_10.21.0.10
 switchport access vlan 21
 switchport mode access

! e2/2 -> App-Server-Backup (10.20.0.11)
interface e2/2
 description App-Servers_APP-SERVER-BKP_10.20.0.11
 switchport access vlan 20
 switchport mode access

! e2/3 -> Trunk to SW-Security-Mgmt
interface e2/3
 description TRUNK_SW-Security-Mgmt_PRIMARY
 switchport trunk allowed vlan 20,21,30,40,99,100
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk
end
```

---

### SrvSW2 — ABR Server Zone · Lo0: 10.255.0.8

```
conf t
! Po1 -> SrvSW1
interface range e1/0-1
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 1 mode active

! Po2 -> CoreSW2
interface range e0/0-1
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 2 mode active

! Po3 -> CoreSW1
interface range e0/2-3
 no switchport
 no ip address
 channel-protocol lacp
 channel-group 3 mode active

! e2/0 -> Database-Server (10.30.0.10)
interface e2/0
 description Database_DB-SERVER_10.30.0.10
 switchport access vlan 30
 switchport mode access

! e2/1 -> File-Server-Backup (10.21.0.11)
interface e2/1
 description File-Servers_FILE-SERVER-BKP_10.21.0.11
 switchport access vlan 21
 switchport mode access

! e2/2 -> Trunk to SW-Security-Mgmt
interface e2/2
 description TRUNK_SW-Security-Mgmt_SECONDARY
 switchport trunk allowed vlan 20,21,30,40,99,100
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e2/3 -> DNS-Server (10.20.0.20)
interface e2/3
 description App-Servers_DNS-SERVER_10.20.0.20
 switchport access vlan 20
 switchport mode access
end
```

---

### SW-Security-Mgmt — L2 Security Zone

```
conf t
! e0/0 -> Trunk to SrvSW1
interface e0/0
 switchport trunk allowed vlan 20,21,30,40,99,100
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e0/1 -> Trunk to SrvSW2
interface e0/1
 switchport trunk allowed vlan 20,21,30,40,99,100
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

! e0/2 -> IDS Management (10.40.0.10)
interface e0/2
 description IDS_10.40.0.10
 switchport access vlan 40
 switchport mode access

! e0/3 -> IDS RSPAN Promiscuous NIC
interface e0/3
 description RSPAN_IDS_eth1_promiscuous
 switchport access vlan 100
 switchport mode access

! e1/3 -> TACACS Server (10.40.0.60)
interface e1/3
 description TACACS_10.40.0.60
 switchport access vlan 40
 switchport mode access

! e2/0 -> RADIUS Server (10.40.0.61)
interface e2/0
 description RADIUS_10.40.0.61
 switchport access vlan 40
 switchport mode access
end
```

---

### AccSW1 — B1 · Primary: DistSW1(e2/0) · Cross: DistSW2(e1/0)

```
conf t
interface e0/0
 switchport trunk allowed vlan 110-113,150-152,199,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk
interface e0/1
 switchport trunk allowed vlan 110-113,150-152,199,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

interface e0/2
 description VPC-General-Users-1
 switchport access vlan 110
 switchport mode access
interface e0/3
 description VPC-Finance-1
 switchport access vlan 111
 switchport mode access
interface e1/0
 description VPC-HR-1
 switchport access vlan 112
 switchport mode access
end
```

---

### AccSW2 — B1 · Primary: DistSW1(e2/1) · Cross: DistSW2(e1/1)

```
conf t
interface e0/0
 switchport trunk allowed vlan 110-113,150-152,199,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk
interface e0/1
 switchport trunk allowed vlan 110-113,150-152,199,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

interface e0/2
 description VPC-IT-Admin-1
 switchport access vlan 113
 switchport mode access
interface e0/3
 description VPC-VoIP-1
 switchport access vlan 150
 switchport mode access
interface e1/0
 description VPC-Guest-WiFi-1
 switchport access vlan 151
 switchport mode access
end
```

---

### AccSW3 — B1 · Primary: DistSW1(e2/2) · Cross: DistSW2(e1/2)

```
conf t
interface e0/0
 switchport trunk allowed vlan 110-113,150-152,199,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk
interface e0/1
 switchport trunk allowed vlan 110-113,150-152,199,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

interface e0/2
 description VPC-IoT-1
 switchport access vlan 152
 switchport mode access
interface e0/3
 description VPC-General-Users-2
 switchport access vlan 110
 switchport mode access
interface e1/0
 description VPC-Finance-2
 switchport access vlan 111
 switchport mode access
end
```

---

### AccSW4 — B2 · Primary: DistSW2(e2/0) · Cross: DistSW1(e1/0)

```
conf t
interface e0/0
 switchport trunk allowed vlan 210-213,250-252,299,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk
interface e0/1
 switchport trunk allowed vlan 210-213,250-252,299,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

interface e0/2
 description VPC-IoT-2
 switchport access vlan 252
 switchport mode access
interface e0/3
 description VPC-General-Users-3
 switchport access vlan 210
 switchport mode access
interface e1/0
 description VPC-Finance-3
 switchport access vlan 211
 switchport mode access
end
```

---

### AccSW5 — B2 · Primary: DistSW2(e2/1) · Cross: DistSW1(e1/1)

```
conf t
interface e0/0
 switchport trunk allowed vlan 210-213,250-252,299,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk
interface e0/1
 switchport trunk allowed vlan 210-213,250-252,299,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

interface e0/2
 description VPC-IT-Admin-2
 switchport access vlan 213
 switchport mode access
interface e0/3
 description VPC-VoIP-2
 switchport access vlan 250
 switchport mode access
interface e1/0
 description VPC-Guest-WiFi-2
 switchport access vlan 251
 switchport mode access
end
```

---

### AccSW6 — B2 · Primary: DistSW2(e2/2) · Cross: DistSW1(e1/2)

```
conf t
interface e0/0
 switchport trunk allowed vlan 210-213,250-252,299,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk
interface e0/1
 switchport trunk allowed vlan 210-213,250-252,299,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

interface e0/2
 description VPC-General-Users-4
 switchport access vlan 210
 switchport mode access
interface e0/3
 description VPC-Finance-4
 switchport access vlan 211
 switchport mode access
interface e1/0
 description VPC-HR-2
 switchport access vlan 212
 switchport mode access
end
```

---

### AccSW7 — B3 · Primary: DistSW3(e2/0) · Cross: DistSW4(e1/0)

```
conf t
interface e0/0
 switchport trunk allowed vlan 310-313,350-352,399,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk
interface e0/1
 switchport trunk allowed vlan 310-313,350-352,399,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

interface e0/2
 description VPC-General-Users-5
 switchport access vlan 310
 switchport mode access
interface e0/3
 description VPC-Finance-5
 switchport access vlan 311
 switchport mode access
interface e1/0
 description VPC-HR-3
 switchport access vlan 312
 switchport mode access
end
```

---

### AccSW8 — B3 · Primary: DistSW3(e2/1) · Cross: DistSW4(e1/1)

```
conf t
interface e0/0
 switchport trunk allowed vlan 310-313,350-352,399,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk
interface e0/1
 switchport trunk allowed vlan 310-313,350-352,399,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

interface e0/2
 description VPC-IT-Admin-3
 switchport access vlan 313
 switchport mode access
interface e0/3
 description VPC-VoIP-3
 switchport access vlan 350
 switchport mode access
interface e1/0
 description VPC-Guest-WiFi-3
 switchport access vlan 351
 switchport mode access
end
```

---

### AccSW9 — B3 · Primary: DistSW3(e2/2) · Cross: DistSW4(e1/2)

```
conf t
interface e0/0
 switchport trunk allowed vlan 310-313,350-352,399,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk
interface e0/1
 switchport trunk allowed vlan 310-313,350-352,399,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

interface e0/2
 description VPC-IoT-3
 switchport access vlan 352
 switchport mode access
interface e0/3
 description VPC-General-Users-6
 switchport access vlan 310
 switchport mode access
interface e1/0
 description VPC-Finance-6
 switchport access vlan 311
 switchport mode access
end
```

---

### AccSW10 — B4 · Primary: DistSW4(e2/1) · Cross: DistSW3(e1/0)

```
conf t
interface e0/0
 switchport trunk allowed vlan 410-413,450-452,499,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk
interface e0/1
 switchport trunk allowed vlan 410-413,450-452,499,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

interface e0/2
 description VPC-General-Users-7
 switchport access vlan 410
 switchport mode access
interface e0/3
 description VPC-Finance-7
 switchport access vlan 411
 switchport mode access
interface e1/0
 description VPC-HR-4
 switchport access vlan 412
 switchport mode access
end
```

---

### AccSW11 — B4 · Primary: DistSW4(e2/0) · Cross: DistSW3(e1/1)

```
conf t
interface e0/0
 switchport trunk allowed vlan 410-413,450-452,499,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk
interface e0/1
 switchport trunk allowed vlan 410-413,450-452,499,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

interface e0/2
 description VPC-IT-Admin-4
 switchport access vlan 413
 switchport mode access
interface e0/3
 description VPC-VoIP-4
 switchport access vlan 450
 switchport mode access
interface e1/0
 description VPC-Guest-WiFi-4
 switchport access vlan 451
 switchport mode access
end
```

---

### AccSW12 — B4 · Primary: DistSW4(e1/3) · Cross: DistSW3(e1/2)

```
conf t
interface e0/0
 switchport trunk allowed vlan 410-413,450-452,499,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk
interface e0/1
 switchport trunk allowed vlan 410-413,450-452,499,999
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport mode trunk

interface e0/2
 description VPC-IoT-4
 switchport access vlan 452
 switchport mode access
interface e0/3
 description VPC-General-Users-8
 switchport access vlan 410
 switchport mode access
interface e1/0
 description VPC-Finance-8
 switchport access vlan 411
 switchport mode access
end
```

---

# Phase 4 — Blackhole Unused Ports

> **This phase ONLY:** VLAN 999 assignment + shutdown. No `no cdp enable` (Phase 15), no `no lldp` (Phase 15).

All switches have ports e0/0 through e3/3 (16 ports total).

### Blackhole Summary

| Switch | Active Ports | Blackhole Ports | Count |
|--------|-------------|-----------------|-------|
| CoreSW1 | e0/0-3, e1/0-3, e2/0-3, e3/0-3 | None (all 16 active) | 0 |
| CoreSW2 | e0/0-3, e1/0-3, e2/0-3, e3/0-3 | None (all 16 active) | 0 |
| DistSW1-4 | e0/0-3, e1/0-3, e2/0-3 | e3/0-3 | 4 |
| SrvSW1-2 | e0/0-3, e1/0-1, e2/0-3 | e1/2-3, e3/0-3 | 6 |
| SW-Sec-Mgmt | e0/0-3, e1/3, e2/0 | e1/0-2, e2/1-3, e3/0-3 | 10 |
| AccSW1-12 | e0/0-3, e1/0 | e1/1-3, e2/0-3, e3/0-3 | 11 |

### CoreSW1, CoreSW2

*No blackhole needed — all 16 ports active.*

### DistSW1, DistSW2, DistSW3, DistSW4

```
conf t
interface range e3/0-3
 switchport access vlan 999
 switchport mode access
 shutdown
end
```

### SrvSW1, SrvSW2

```
conf t
interface range e1/2-3, e3/0-3
 switchport access vlan 999
 switchport mode access
 shutdown
end
```

### SW-Security-Mgmt

```
conf t
interface range e1/0-2, e2/1-3, e3/0-3
 switchport access vlan 999
 switchport mode access
 shutdown
end
```

### AccSW1 through AccSW12

```
conf t
interface range e1/1-3, e2/0-3, e3/0-3
 switchport access vlan 999
 switchport mode access
 shutdown
end
```

---

# Phase 5 — Spanning Tree (Rapid PVST+)

> **This phase ONLY:** STP mode, root priorities, portfast, bpduguard.

### All 21 Switches — Base STP

```
conf t
spanning-tree mode rapid-pvst
spanning-tree extend system-id
end
```

### Per-VLAN Root Bridge Priorities

#### DistSW1 — Root B1 (4096) / Backup B2 (8192)

```
conf t
spanning-tree vlan 110-113,150-152,199 priority 4096
spanning-tree vlan 210-213,250-252,299 priority 8192
end
```

#### DistSW2 — Root B2 (4096) / Backup B1 (8192)

```
conf t
spanning-tree vlan 210-213,250-252,299 priority 4096
spanning-tree vlan 110-113,150-152,199 priority 8192
end
```

#### DistSW3 — Root B3 (4096) / Backup B4 (8192)

```
conf t
spanning-tree vlan 310-313,350-352,399 priority 4096
spanning-tree vlan 410-413,450-452,499 priority 8192
end
```

#### DistSW4 — Root B4 (4096) / Backup B3 (8192)

```
conf t
spanning-tree vlan 410-413,450-452,499 priority 4096
spanning-tree vlan 310-313,350-352,399 priority 8192
end
```

### Portfast and BPDU Guard (all end-device access ports)

#### SrvSW1 — Server ports: e2/0, e2/1, e2/2

```
conf t
interface range e2/0-2
 spanning-tree portfast edge
 spanning-tree bpduguard enable
end
```

#### SrvSW2 — Server ports: e2/0, e2/1, e2/3

```
conf t
interface e2/0
 spanning-tree portfast edge
 spanning-tree bpduguard enable
interface e2/1
 spanning-tree portfast edge
 spanning-tree bpduguard enable
interface e2/3
 spanning-tree portfast edge
 spanning-tree bpduguard enable
end
```

#### SW-Security-Mgmt — End-device ports: e0/2, e1/3, e2/0

```
conf t
interface e0/2
 spanning-tree portfast edge
 spanning-tree bpduguard enable
interface e1/3
 spanning-tree portfast edge
 spanning-tree bpduguard enable
interface e2/0
 spanning-tree portfast edge
 spanning-tree bpduguard enable
end
```

#### AccSW1 through AccSW12 — VPC ports: e0/2, e0/3, e1/0

```
conf t
interface range e0/2-3
 spanning-tree portfast edge
 spanning-tree bpduguard enable
interface e1/0
 spanning-tree portfast edge
 spanning-tree bpduguard enable
end
```

### Verification

```
show spanning-tree summary
show spanning-tree vlan 110 | include Root  ! -> DistSW1
show spanning-tree vlan 210 | include Root  ! -> DistSW2
show spanning-tree vlan 310 | include Root  ! -> DistSW3
show spanning-tree vlan 410 | include Root  ! -> DistSW4
```

---

*HORUS — UTCNBOGYOU Enterprise Network — Section A: Layer 2 Foundation*
*Phases 1–5 · Each phase contains ONLY its own commands*
*v21 Final — May 2026*
