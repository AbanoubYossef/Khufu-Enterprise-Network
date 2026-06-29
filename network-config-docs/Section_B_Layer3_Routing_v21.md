# HORUS Project — UTCNBOGYOU Enterprise Network
> *An AI-Powered Enterprise Network Architecture with Protocol-Level Micro-Segmentation and XGBoost-Based Intrusion Detection*

---

# HORUS — UTCNBOGYOU Enterprise Network — Section B: Layer 3 Routing

**Phases 6–10 · All 8 L3 Switches + 13 L2 Switches · Each phase contains ONLY its own commands**

> **Phase split:**
> - Phase 6 — Port-Channel IPs & Loopbacks
> - Phase 7 — SVIs (IP addresses only)
> - Phase 8 — HSRPv2 (standby groups only)
> - Phase 9 — IP SLA & Object Tracking
> - Phase 10 — OSPF
>
> **NOT here:** `ip helper-address` → DHCP Server phase (Section C)

---

# Phase 6 — L3 Port-Channel IP Addressing & Loopbacks

> **This phase ONLY:** `ip routing`, Loopback0 IPs, Port-channel IPs.

---

### CoreSW1 — Lo0: 10.255.0.1

```
conf t
ip routing

interface Loopback0
 ip address 10.255.0.1 255.255.255.255

interface Port-channel1
 no switchport
 ip address 10.0.0.1 255.255.255.252

interface Port-channel2
 no switchport
 ip address 10.0.1.1 255.255.255.252

interface Port-channel3
 no switchport
 ip address 10.0.2.1 255.255.255.252

interface Port-channel4
 no switchport
 ip address 10.0.3.1 255.255.255.252

interface Port-channel5
 no switchport
 ip address 10.0.4.1 255.255.255.252

interface Port-channel6
 no switchport
 ip address 10.0.20.1 255.255.255.252

interface Port-channel7
 no switchport
 ip address 10.0.24.1 255.255.255.252
end
```

---

### CoreSW2 — Lo0: 10.255.0.2

```
conf t
ip routing

interface Loopback0
 ip address 10.255.0.2 255.255.255.255

interface Port-channel1
 no switchport
 ip address 10.0.0.2 255.255.255.252

interface Port-channel2
 no switchport
 ip address 10.0.7.1 255.255.255.252

interface Port-channel3
 no switchport
 ip address 10.0.8.1 255.255.255.252

interface Port-channel4
 no switchport
 ip address 10.0.5.1 255.255.255.252

interface Port-channel5
 no switchport
 ip address 10.0.6.1 255.255.255.252

interface Port-channel6
 no switchport
 ip address 10.0.21.1 255.255.255.252

interface Port-channel7
 no switchport
 ip address 10.0.23.1 255.255.255.252
end
```

---

### DistSW1 — Lo0: 10.255.0.3

```
conf t
ip routing

interface Loopback0
 ip address 10.255.0.3 255.255.255.255

interface Port-channel1
 no switchport
 ip address 10.0.5.2 255.255.255.252

interface Port-channel2
 no switchport
 ip address 10.0.1.2 255.255.255.252

interface Port-channel3
 no switchport
 ip address 10.0.10.1 255.255.255.252
end
```

---

### DistSW2 — Lo0: 10.255.0.4

```
conf t
ip routing

interface Loopback0
 ip address 10.255.0.4 255.255.255.255

interface Port-channel1
 no switchport
 ip address 10.0.2.2 255.255.255.252

interface Port-channel2
 no switchport
 ip address 10.0.6.2 255.255.255.252

interface Port-channel3
 no switchport
 ip address 10.0.10.2 255.255.255.252
end
```

---

### DistSW3 — Lo0: 10.255.0.5

```
conf t
ip routing

interface Loopback0
 ip address 10.255.0.5 255.255.255.255

interface Port-channel1
 no switchport
 ip address 10.0.7.2 255.255.255.252

interface Port-channel2
 no switchport
 ip address 10.0.3.2 255.255.255.252

interface Port-channel3
 no switchport
 ip address 10.0.11.1 255.255.255.252
end
```

---

### DistSW4 — Lo0: 10.255.0.6

```
conf t
ip routing

interface Loopback0
 ip address 10.255.0.6 255.255.255.255

interface Port-channel1
 no switchport
 ip address 10.0.8.2 255.255.255.252

interface Port-channel2
 no switchport
 ip address 10.0.4.2 255.255.255.252

interface Port-channel3
 no switchport
 ip address 10.0.11.2 255.255.255.252
end
```

---

### SrvSW1 — Lo0: 10.255.0.7

```
conf t
ip routing

interface Loopback0
 ip address 10.255.0.7 255.255.255.255

interface Port-channel1
 no switchport
 ip address 10.0.22.1 255.255.255.252

interface Port-channel2
 no switchport
 ip address 10.0.20.2 255.255.255.252

interface Port-channel3
 no switchport
 ip address 10.0.23.2 255.255.255.252
end
```

---

### SrvSW2 — Lo0: 10.255.0.8

```
conf t
ip routing

interface Loopback0
 ip address 10.255.0.8 255.255.255.255

interface Port-channel1
 no switchport
 ip address 10.0.22.2 255.255.255.252

interface Port-channel2
 no switchport
 ip address 10.0.21.2 255.255.255.252

interface Port-channel3
 no switchport
 ip address 10.0.24.2 255.255.255.252
end
```

---

### IP Addressing Summary

#### Core-to-Core

| Link | IP | Remote | Remote IP |
|------|----|--------|-----------|
| CoreSW1 Po1 | 10.0.0.1/30 | CoreSW2 Po1 | 10.0.0.2 |

#### Core-to-Distribution

| Link | IP | Remote | Remote IP |
|------|----|--------|-----------|
| CoreSW1 Po2 | 10.0.1.1/30 | DistSW1 Po2 | 10.0.1.2 |
| CoreSW1 Po3 | 10.0.2.1/30 | DistSW2 Po1 | 10.0.2.2 |
| CoreSW1 Po4 | 10.0.3.1/30 | DistSW3 Po2 | 10.0.3.2 |
| CoreSW1 Po5 | 10.0.4.1/30 | DistSW4 Po2 | 10.0.4.2 |
| CoreSW2 Po4 | 10.0.5.1/30 | DistSW1 Po1 | 10.0.5.2 |
| CoreSW2 Po5 | 10.0.6.1/30 | DistSW2 Po2 | 10.0.6.2 |
| CoreSW2 Po2 | 10.0.7.1/30 | DistSW3 Po1 | 10.0.7.2 |
| CoreSW2 Po3 | 10.0.8.1/30 | DistSW4 Po1 | 10.0.8.2 |

#### Inter-Distribution

| Link | IP | Remote | Remote IP |
|------|----|--------|-----------|
| DistSW1 Po3 | 10.0.10.1/30 | DistSW2 Po3 | 10.0.10.2 |
| DistSW3 Po3 | 10.0.11.1/30 | DistSW4 Po3 | 10.0.11.2 |

#### Core-to-Server / Inter-Server

| Link | IP | Remote | Remote IP |
|------|----|--------|-----------|
| CoreSW1 Po6 | 10.0.20.1/30 | SrvSW1 Po2 | 10.0.20.2 |
| CoreSW2 Po6 | 10.0.21.1/30 | SrvSW2 Po2 | 10.0.21.2 |
| SrvSW1 Po1 | 10.0.22.1/30 | SrvSW2 Po1 | 10.0.22.2 |
| CoreSW2 Po7 | 10.0.23.1/30 | SrvSW1 Po3 | 10.0.23.2 |
| CoreSW1 Po7 | 10.0.24.1/30 | SrvSW2 Po3 | 10.0.24.2 |

---

# Phase 7 — SVIs (IP Addresses Only)

> **This phase ONLY:** SVI creation, IP address assignment.
>
> **NOT here:** `ip helper-address` (DHCP phase in Section C), HSRP (Phase 8), hardening.

---

### SVI Addressing Scheme

| VLAN | Subnet | Active SW (.1) | Standby SW (.2) | HSRP VIP |
|------|--------|----------------|-----------------|----------|
| **Building 1 (DistSW1 active / DistSW2 standby)** |
| 110 General | 10.10.1.0/24 | DistSW1 | DistSW2 | .254 |
| 111 Finance | 10.11.1.0/24 | DistSW1 | DistSW2 | .254 |
| 112 HR | 10.12.1.0/24 | DistSW1 | DistSW2 | .254 |
| 113 IT-Admin | 10.13.1.0/24 | DistSW1 | DistSW2 | .254 |
| 150 VoIP | 10.50.1.0/24 | DistSW1 | DistSW2 | .254 |
| 151 Guest | 10.51.1.0/24 | DistSW1 | DistSW2 | .254 |
| 152 IoT | 10.52.1.0/24 | DistSW1 | DistSW2 | .254 |
| 199 Mgmt | 10.99.1.0/24 | DistSW1 | DistSW2 | .254 |
| **Building 2 (DistSW2 active / DistSW1 standby)** |
| 210 General | 10.10.2.0/24 | DistSW2 | DistSW1 | .254 |
| 211 Finance | 10.11.2.0/24 | DistSW2 | DistSW1 | .254 |
| 212 HR | 10.12.2.0/24 | DistSW2 | DistSW1 | .254 |
| 213 IT-Admin | 10.13.2.0/24 | DistSW2 | DistSW1 | .254 |
| 250 VoIP | 10.50.2.0/24 | DistSW2 | DistSW1 | .254 |
| 251 Guest | 10.51.2.0/24 | DistSW2 | DistSW1 | .254 |
| 252 IoT | 10.52.2.0/24 | DistSW2 | DistSW1 | .254 |
| 299 Mgmt | 10.99.2.0/24 | DistSW2 | DistSW1 | .254 |
| **Building 3 (DistSW3 active / DistSW4 standby)** |
| 310 General | 10.10.3.0/24 | DistSW3 | DistSW4 | .254 |
| 311 Finance | 10.11.3.0/24 | DistSW3 | DistSW4 | .254 |
| 312 HR | 10.12.3.0/24 | DistSW3 | DistSW4 | .254 |
| 313 IT-Admin | 10.13.3.0/24 | DistSW3 | DistSW4 | .254 |
| 350 VoIP | 10.50.3.0/24 | DistSW3 | DistSW4 | .254 |
| 351 Guest | 10.51.3.0/24 | DistSW3 | DistSW4 | .254 |
| 352 IoT | 10.52.3.0/24 | DistSW3 | DistSW4 | .254 |
| 399 Mgmt | 10.99.3.0/24 | DistSW3 | DistSW4 | .254 |
| **Building 4 (DistSW4 active / DistSW3 standby)** |
| 410 General | 10.10.4.0/24 | DistSW4 | DistSW3 | .254 |
| 411 Finance | 10.11.4.0/24 | DistSW4 | DistSW3 | .254 |
| 412 HR | 10.12.4.0/24 | DistSW4 | DistSW3 | .254 |
| 413 IT-Admin | 10.13.4.0/24 | DistSW4 | DistSW3 | .254 |
| 450 VoIP | 10.50.4.0/24 | DistSW4 | DistSW3 | .254 |
| 451 Guest | 10.51.4.0/24 | DistSW4 | DistSW3 | .254 |
| 452 IoT | 10.52.4.0/24 | DistSW4 | DistSW3 | .254 |
| 499 Mgmt | 10.99.4.0/24 | DistSW4 | DistSW3 | .254 |
| **Server Zone (SrvSW1 active / SrvSW2 standby)** |
| 20 App-Servers | 10.20.0.0/24 | SrvSW1 (.252) | SrvSW2 (.253) | .1 |
| 21 File-Servers | 10.21.0.0/24 | SrvSW1 (.252) | SrvSW2 (.253) | .1 |
| 30 Database | 10.30.0.0/24 | SrvSW1 (.252) | SrvSW2 (.253) | .1 |
| 40 Security | 10.40.0.0/24 | SrvSW1 (.252) | SrvSW2 (.253) | .1 |

---

### DistSW1 — SVIs: B1 (.1) + B2 (.2)

```
conf t
! === B1 SVIs (active side — .1 address) ===
interface Vlan110
 ip address 10.10.1.1 255.255.255.0
interface Vlan111
 ip address 10.11.1.1 255.255.255.0
interface Vlan112
 ip address 10.12.1.1 255.255.255.0
interface Vlan113
 ip address 10.13.1.1 255.255.255.0
interface Vlan150
 ip address 10.50.1.1 255.255.255.0
interface Vlan151
 ip address 10.51.1.1 255.255.255.0
interface Vlan152
 ip address 10.52.1.1 255.255.255.0
interface Vlan199
 ip address 10.99.1.1 255.255.255.0

! === B2 SVIs (standby side — .2 address) ===
interface Vlan210
 ip address 10.10.2.2 255.255.255.0
interface Vlan211
 ip address 10.11.2.2 255.255.255.0
interface Vlan212
 ip address 10.12.2.2 255.255.255.0
interface Vlan213
 ip address 10.13.2.2 255.255.255.0
interface Vlan250
 ip address 10.50.2.2 255.255.255.0
interface Vlan251
 ip address 10.51.2.2 255.255.255.0
interface Vlan252
 ip address 10.52.2.2 255.255.255.0
interface Vlan299
 ip address 10.99.2.2 255.255.255.0
end
```

---

### DistSW2 — SVIs: B2 (.1) + B1 (.2)

```
conf t
! === B2 SVIs (active side — .1 address) ===
interface Vlan210
 ip address 10.10.2.1 255.255.255.0
interface Vlan211
 ip address 10.11.2.1 255.255.255.0
interface Vlan212
 ip address 10.12.2.1 255.255.255.0
interface Vlan213
 ip address 10.13.2.1 255.255.255.0
interface Vlan250
 ip address 10.50.2.1 255.255.255.0
interface Vlan251
 ip address 10.51.2.1 255.255.255.0
interface Vlan252
 ip address 10.52.2.1 255.255.255.0
interface Vlan299
 ip address 10.99.2.1 255.255.255.0

! === B1 SVIs (standby side — .2 address) ===
interface Vlan110
 ip address 10.10.1.2 255.255.255.0
interface Vlan111
 ip address 10.11.1.2 255.255.255.0
interface Vlan112
 ip address 10.12.1.2 255.255.255.0
interface Vlan113
 ip address 10.13.1.2 255.255.255.0
interface Vlan150
 ip address 10.50.1.2 255.255.255.0
interface Vlan151
 ip address 10.51.1.2 255.255.255.0
interface Vlan152
 ip address 10.52.1.2 255.255.255.0
interface Vlan199
 ip address 10.99.1.2 255.255.255.0
end
```

---

### DistSW3 — SVIs: B3 (.1) + B4 (.2)

```
conf t
! === B3 SVIs (active side — .1 address) ===
interface Vlan310
 ip address 10.10.3.1 255.255.255.0
interface Vlan311
 ip address 10.11.3.1 255.255.255.0
interface Vlan312
 ip address 10.12.3.1 255.255.255.0
interface Vlan313
 ip address 10.13.3.1 255.255.255.0
interface Vlan350
 ip address 10.50.3.1 255.255.255.0
interface Vlan351
 ip address 10.51.3.1 255.255.255.0
interface Vlan352
 ip address 10.52.3.1 255.255.255.0
interface Vlan399
 ip address 10.99.3.1 255.255.255.0

! === B4 SVIs (standby side — .2 address) ===
interface Vlan410
 ip address 10.10.4.2 255.255.255.0
interface Vlan411
 ip address 10.11.4.2 255.255.255.0
interface Vlan412
 ip address 10.12.4.2 255.255.255.0
interface Vlan413
 ip address 10.13.4.2 255.255.255.0
interface Vlan450
 ip address 10.50.4.2 255.255.255.0
interface Vlan451
 ip address 10.51.4.2 255.255.255.0
interface Vlan452
 ip address 10.52.4.2 255.255.255.0
interface Vlan499
 ip address 10.99.4.2 255.255.255.0
end
```

---

### DistSW4 — SVIs: B4 (.1) + B3 (.2)

```
conf t
! === B4 SVIs (active side — .1 address) ===
interface Vlan410
 ip address 10.10.4.1 255.255.255.0
interface Vlan411
 ip address 10.11.4.1 255.255.255.0
interface Vlan412
 ip address 10.12.4.1 255.255.255.0
interface Vlan413
 ip address 10.13.4.1 255.255.255.0
interface Vlan450
 ip address 10.50.4.1 255.255.255.0
interface Vlan451
 ip address 10.51.4.1 255.255.255.0
interface Vlan452
 ip address 10.52.4.1 255.255.255.0
interface Vlan499
 ip address 10.99.4.1 255.255.255.0

! === B3 SVIs (standby side — .2 address) ===
interface Vlan310
 ip address 10.10.3.2 255.255.255.0
interface Vlan311
 ip address 10.11.3.2 255.255.255.0
interface Vlan312
 ip address 10.12.3.2 255.255.255.0
interface Vlan313
 ip address 10.13.3.2 255.255.255.0
interface Vlan350
 ip address 10.50.3.2 255.255.255.0
interface Vlan351
 ip address 10.51.3.2 255.255.255.0
interface Vlan352
 ip address 10.52.3.2 255.255.255.0
interface Vlan399
 ip address 10.99.3.2 255.255.255.0
end
```

---

### SrvSW1 — Server SVIs (.252)

```
conf t
interface Vlan20
 description App-Servers
 ip address 10.20.0.252 255.255.255.0
interface Vlan21
 description File-Servers
 ip address 10.21.0.252 255.255.255.0
interface Vlan30
 description Database
 ip address 10.30.0.252 255.255.255.0
interface Vlan40
 description Security-Systems
 ip address 10.40.0.252 255.255.255.0
end
```

---

### SrvSW2 — Server SVIs (.253)

```
conf t
interface Vlan20
 description App-Servers
 ip address 10.20.0.253 255.255.255.0
interface Vlan21
 description File-Servers
 ip address 10.21.0.253 255.255.255.0
interface Vlan30
 description Database
 ip address 10.30.0.253 255.255.255.0
interface Vlan40
 description Security-Systems
 ip address 10.40.0.253 255.255.255.0
end
```

---

### Access Switch Management SVIs (L2 switches)

| Switch | VLAN | IP | Gateway |
|--------|------|----|---------|
| AccSW1 | 199 | 10.99.1.11 | 10.99.1.254 |
| AccSW2 | 199 | 10.99.1.12 | 10.99.1.254 |
| AccSW3 | 199 | 10.99.1.13 | 10.99.1.254 |
| AccSW4 | 299 | 10.99.2.14 | 10.99.2.254 |
| AccSW5 | 299 | 10.99.2.15 | 10.99.2.254 |
| AccSW6 | 299 | 10.99.2.16 | 10.99.2.254 |
| AccSW7 | 399 | 10.99.3.17 | 10.99.3.254 |
| AccSW8 | 399 | 10.99.3.18 | 10.99.3.254 |
| AccSW9 | 399 | 10.99.3.19 | 10.99.3.254 |
| AccSW10 | 499 | 10.99.4.20 | 10.99.4.254 |
| AccSW11 | 499 | 10.99.4.21 | 10.99.4.254 |
| AccSW12 | 499 | 10.99.4.22 | 10.99.4.254 |

#### AccSW1

```
conf t
interface Vlan199
 ip address 10.99.1.11 255.255.255.0
ip default-gateway 10.99.1.254
end
```

#### AccSW2

```
conf t
interface Vlan199
 ip address 10.99.1.12 255.255.255.0
ip default-gateway 10.99.1.254
end
```

#### AccSW3

```
conf t
interface Vlan199
 ip address 10.99.1.13 255.255.255.0
ip default-gateway 10.99.1.254
end
```

#### AccSW4

```
conf t
interface Vlan299
 ip address 10.99.2.14 255.255.255.0
ip default-gateway 10.99.2.254
end
```

#### AccSW5

```
conf t
interface Vlan299
 ip address 10.99.2.15 255.255.255.0
ip default-gateway 10.99.2.254
end
```

#### AccSW6

```
conf t
interface Vlan299
 ip address 10.99.2.16 255.255.255.0
ip default-gateway 10.99.2.254
end
```

#### AccSW7

```
conf t
interface Vlan399
 ip address 10.99.3.17 255.255.255.0
ip default-gateway 10.99.3.254
end
```

#### AccSW8

```
conf t
interface Vlan399
 ip address 10.99.3.18 255.255.255.0
ip default-gateway 10.99.3.254
end
```

#### AccSW9

```
conf t
interface Vlan399
 ip address 10.99.3.19 255.255.255.0
ip default-gateway 10.99.3.254
end
```

#### AccSW10

```
conf t
interface Vlan499
 ip address 10.99.4.20 255.255.255.0
ip default-gateway 10.99.4.254
end
```

#### AccSW11

```
conf t
interface Vlan499
 ip address 10.99.4.21 255.255.255.0
ip default-gateway 10.99.4.254
end
```

#### AccSW12

```
conf t
interface Vlan499
 ip address 10.99.4.22 255.255.255.0
ip default-gateway 10.99.4.254
end
```

#### SW-Security-Mgmt

```
conf t
interface Vlan40
 ip address 10.40.0.50 255.255.255.0
ip default-gateway 10.40.0.252
end
```

---

# Phase 8 — HSRPv2

> **This phase ONLY:** `standby` commands on existing SVIs. SVIs already have IPs from Phase 7.

### HSRP Rules

- **Active switch:** priority 150 + preempt
- **Standby switch:** default priority 100, no preempt
- **VIP:** .254 for building VLANs, .1 for server VLANs
- **Timers:** 1 second hello, 3 second hold
- **Auth:** MD5 key-string

---

### DistSW1 — Active B1 / Standby B2

```
conf t
! === B1 — Active (priority 150, preempt) ===
interface Vlan110
 standby version 2
 standby 110 ip 10.10.1.254
 standby 110 timers 1 3
 standby 110 priority 150
 standby 110 preempt
 standby 110 authentication md5 key-string Ci$c0@UTCN123

interface Vlan111
 standby version 2
 standby 111 ip 10.11.1.254
 standby 111 timers 1 3
 standby 111 priority 150
 standby 111 preempt
 standby 111 authentication md5 key-string Ci$c0@UTCN123

interface Vlan112
 standby version 2
 standby 112 ip 10.12.1.254
 standby 112 timers 1 3
 standby 112 priority 150
 standby 112 preempt
 standby 112 authentication md5 key-string Ci$c0@UTCN123

interface Vlan113
 standby version 2
 standby 113 ip 10.13.1.254
 standby 113 timers 1 3
 standby 113 priority 150
 standby 113 preempt
 standby 113 authentication md5 key-string Ci$c0@UTCN123

interface Vlan150
 standby version 2
 standby 150 ip 10.50.1.254
 standby 150 timers 1 3
 standby 150 priority 150
 standby 150 preempt
 standby 150 authentication md5 key-string Ci$c0@UTCN123

interface Vlan151
 standby version 2
 standby 151 ip 10.51.1.254
 standby 151 timers 1 3
 standby 151 priority 150
 standby 151 preempt
 standby 151 authentication md5 key-string Ci$c0@UTCN123

interface Vlan152
 standby version 2
 standby 152 ip 10.52.1.254
 standby 152 timers 1 3
 standby 152 priority 150
 standby 152 preempt
 standby 152 authentication md5 key-string Ci$c0@UTCN123

interface Vlan199
 standby version 2
 standby 199 ip 10.99.1.254
 standby 199 timers 1 3
 standby 199 priority 150
 standby 199 preempt
 standby 199 authentication md5 key-string Ci$c0@UTCN123

! === B2 — Standby (default priority, no preempt) ===
interface Vlan210
 standby version 2
 standby 210 ip 10.10.2.254
 standby 210 timers 1 3
 standby 210 authentication md5 key-string Ci$c0@UTCN123

interface Vlan211
 standby version 2
 standby 211 ip 10.11.2.254
 standby 211 timers 1 3
 standby 211 authentication md5 key-string Ci$c0@UTCN123

interface Vlan212
 standby version 2
 standby 212 ip 10.12.2.254
 standby 212 timers 1 3
 standby 212 authentication md5 key-string Ci$c0@UTCN123

interface Vlan213
 standby version 2
 standby 213 ip 10.13.2.254
 standby 213 timers 1 3
 standby 213 authentication md5 key-string Ci$c0@UTCN123

interface Vlan250
 standby version 2
 standby 250 ip 10.50.2.254
 standby 250 timers 1 3
 standby 250 authentication md5 key-string Ci$c0@UTCN123

interface Vlan251
 standby version 2
 standby 251 ip 10.51.2.254
 standby 251 timers 1 3
 standby 251 authentication md5 key-string Ci$c0@UTCN123

interface Vlan252
 standby version 2
 standby 252 ip 10.52.2.254
 standby 252 timers 1 3
 standby 252 authentication md5 key-string Ci$c0@UTCN123

interface Vlan299
 standby version 2
 standby 299 ip 10.99.2.254
 standby 299 timers 1 3
 standby 299 authentication md5 key-string Ci$c0@UTCN123
end
```

---

### DistSW2 — Active B2 / Standby B1

```
conf t
! === B2 — Active (priority 150, preempt) ===
interface Vlan210
 standby version 2
 standby 210 ip 10.10.2.254
 standby 210 timers 1 3
 standby 210 priority 150
 standby 210 preempt
 standby 210 authentication md5 key-string Ci$c0@UTCN123

interface Vlan211
 standby version 2
 standby 211 ip 10.11.2.254
 standby 211 timers 1 3
 standby 211 priority 150
 standby 211 preempt
 standby 211 authentication md5 key-string Ci$c0@UTCN123

interface Vlan212
 standby version 2
 standby 212 ip 10.12.2.254
 standby 212 timers 1 3
 standby 212 priority 150
 standby 212 preempt
 standby 212 authentication md5 key-string Ci$c0@UTCN123

interface Vlan213
 standby version 2
 standby 213 ip 10.13.2.254
 standby 213 timers 1 3
 standby 213 priority 150
 standby 213 preempt
 standby 213 authentication md5 key-string Ci$c0@UTCN123

interface Vlan250
 standby version 2
 standby 250 ip 10.50.2.254
 standby 250 timers 1 3
 standby 250 priority 150
 standby 250 preempt
 standby 250 authentication md5 key-string Ci$c0@UTCN123

interface Vlan251
 standby version 2
 standby 251 ip 10.51.2.254
 standby 251 timers 1 3
 standby 251 priority 150
 standby 251 preempt
 standby 251 authentication md5 key-string Ci$c0@UTCN123

interface Vlan252
 standby version 2
 standby 252 ip 10.52.2.254
 standby 252 timers 1 3
 standby 252 priority 150
 standby 252 preempt
 standby 252 authentication md5 key-string Ci$c0@UTCN123

interface Vlan299
 standby version 2
 standby 299 ip 10.99.2.254
 standby 299 timers 1 3
 standby 299 priority 150
 standby 299 preempt
 standby 299 authentication md5 key-string Ci$c0@UTCN123

! === B1 — Standby (default priority, no preempt) ===
interface Vlan110
 standby version 2
 standby 110 ip 10.10.1.254
 standby 110 timers 1 3
 standby 110 authentication md5 key-string Ci$c0@UTCN123

interface Vlan111
 standby version 2
 standby 111 ip 10.11.1.254
 standby 111 timers 1 3
 standby 111 authentication md5 key-string Ci$c0@UTCN123

interface Vlan112
 standby version 2
 standby 112 ip 10.12.1.254
 standby 112 timers 1 3
 standby 112 authentication md5 key-string Ci$c0@UTCN123

interface Vlan113
 standby version 2
 standby 113 ip 10.13.1.254
 standby 113 timers 1 3
 standby 113 authentication md5 key-string Ci$c0@UTCN123

interface Vlan150
 standby version 2
 standby 150 ip 10.50.1.254
 standby 150 timers 1 3
 standby 150 authentication md5 key-string Ci$c0@UTCN123

interface Vlan151
 standby version 2
 standby 151 ip 10.51.1.254
 standby 151 timers 1 3
 standby 151 authentication md5 key-string Ci$c0@UTCN123

interface Vlan152
 standby version 2
 standby 152 ip 10.52.1.254
 standby 152 timers 1 3
 standby 152 authentication md5 key-string Ci$c0@UTCN123

interface Vlan199
 standby version 2
 standby 199 ip 10.99.1.254
 standby 199 timers 1 3
 standby 199 authentication md5 key-string Ci$c0@UTCN123
end
```

---

### DistSW3 — Active B3 / Standby B4

> Same pattern. Active B3 VLANs (310-313, 350-352, 399) with priority 150 + preempt. Standby B4 VLANs (410-413, 450-452, 499) with default priority.

```
conf t
! === B3 — Active ===
interface Vlan310
 standby version 2
 standby 310 ip 10.10.3.254
 standby 310 timers 1 3
 standby 310 priority 150
 standby 310 preempt
 standby 310 authentication md5 key-string Ci$c0@UTCN123

! Repeat for Vlan311 (10.11.3.254), Vlan312 (10.12.3.254),
! Vlan313 (10.13.3.254), Vlan350 (10.50.3.254), Vlan351 (10.51.3.254),
! Vlan352 (10.52.3.254) — all priority 150 + preempt

interface Vlan399
 standby version 2
 standby 399 ip 10.99.3.254
 standby 399 timers 1 3
 standby 399 priority 150
 standby 399 preempt
 standby 399 authentication md5 key-string Ci$c0@UTCN123

! === B4 — Standby ===
interface Vlan410
 standby version 2
 standby 410 ip 10.10.4.254
 standby 410 timers 1 3
 standby 410 authentication md5 key-string Ci$c0@UTCN123

! Repeat for Vlan411-413, Vlan450-452 — default priority, no preempt

interface Vlan499
 standby version 2
 standby 499 ip 10.99.4.254
 standby 499 timers 1 3
 standby 499 authentication md5 key-string Ci$c0@UTCN123
end
```

---

### DistSW4 — Active B4 / Standby B3

```
conf t
! === B4 — Active ===
interface Vlan410
 standby version 2
 standby 410 ip 10.10.4.254
 standby 410 timers 1 3
 standby 410 priority 150
 standby 410 preempt
 standby 410 authentication md5 key-string Ci$c0@UTCN123

! Repeat for Vlan411-413, Vlan450-452 — all priority 150 + preempt

interface Vlan499
 standby version 2
 standby 499 ip 10.99.4.254
 standby 499 timers 1 3
 standby 499 priority 150
 standby 499 preempt
 standby 499 authentication md5 key-string Ci$c0@UTCN123

! === B3 — Standby ===
interface Vlan310
 standby version 2
 standby 310 ip 10.10.3.254
 standby 310 timers 1 3
 standby 310 authentication md5 key-string Ci$c0@UTCN123

! Repeat for Vlan311-313, Vlan350-352 — default priority, no preempt

interface Vlan399
 standby version 2
 standby 399 ip 10.99.3.254
 standby 399 timers 1 3
 standby 399 authentication md5 key-string Ci$c0@UTCN123
end
```

---

### SrvSW1 — Active Server VLANs (priority 150 + track 1)

```
conf t
interface Vlan20
 standby version 2
 standby 20 ip 10.20.0.1
 standby 20 timers 1 3
 standby 20 priority 150
 standby 20 preempt
 standby 20 authentication md5 key-string Ci$c0@UTCN123
 standby 20 track 1 decrement 60

interface Vlan21
 standby version 2
 standby 21 ip 10.21.0.1
 standby 21 timers 1 3
 standby 21 priority 150
 standby 21 preempt
 standby 21 authentication md5 key-string Ci$c0@UTCN123
 standby 21 track 1 decrement 60

interface Vlan30
 standby version 2
 standby 30 ip 10.30.0.1
 standby 30 timers 1 3
 standby 30 priority 150
 standby 30 preempt
 standby 30 authentication md5 key-string Ci$c0@UTCN123
 standby 30 track 1 decrement 60

interface Vlan40
 standby version 2
 standby 40 ip 10.40.0.1
 standby 40 timers 1 3
 standby 40 priority 150
 standby 40 preempt
 standby 40 authentication md5 key-string Ci$c0@UTCN123
 standby 40 track 1 decrement 60
end
```

---

### SrvSW2 — Standby Server VLANs (default priority)

```
conf t
interface Vlan20
 standby version 2
 standby 20 ip 10.20.0.1
 standby 20 timers 1 3
 standby 20 authentication md5 key-string Ci$c0@UTCN123

interface Vlan21
 standby version 2
 standby 21 ip 10.21.0.1
 standby 21 timers 1 3
 standby 21 authentication md5 key-string Ci$c0@UTCN123

interface Vlan30
 standby version 2
 standby 30 ip 10.30.0.1
 standby 30 timers 1 3
 standby 30 authentication md5 key-string Ci$c0@UTCN123

interface Vlan40
 standby version 2
 standby 40 ip 10.40.0.1
 standby 40 timers 1 3
 standby 40 authentication md5 key-string Ci$c0@UTCN123
end
```

---

### HSRP Verification

```
show standby brief
! Verify Active/Standby correct per building

show standby
! Detailed: priority, preempt, VIP, timers
```

---

# Phase 9 — IP SLA & Object Tracking

> **This phase ONLY:** IP SLA probes, track objects. Referenced by HSRP `track 1` in Phase 8.

---

### SrvSW1

```
conf t
ip sla 1
 icmp-echo 10.255.0.1 source-interface Loopback0
 frequency 5
ip sla schedule 1 life forever start-time now

track 1 ip sla 1 reachability
end
```

---

### SrvSW2

```
conf t
ip sla 1
 icmp-echo 10.255.0.2 source-interface Loopback0
 frequency 5
ip sla schedule 1 life forever start-time now

track 1 ip sla 1 reachability
end
```

---

### Verification

```
show ip sla statistics
! Verify Return code: OK

show track 1
! State should be: Up
```

---

# Phase 10 — OSPF (Multi-Area, Totally Stubby)

> **This phase ONLY:** OSPF process, router-id, area config, interface assignments, timers, passive-interface, MD5 auth, prefix lists.

### Common config on all 8 L3 switches

```
auto-cost reference-bandwidth 10000
max-metric router-lsa on-startup 60
timers throttle spf 50 200 5000
timers throttle lsa 0 200 5000
max-lsa 1000 warning-only
log-adjacency-changes detail
passive-interface default
```

---

### CoreSW1 — Area 0 only

```
conf t
router ospf 1
 router-id 10.255.0.1
 auto-cost reference-bandwidth 10000
 max-metric router-lsa on-startup 60
 timers throttle spf 50 200 5000
 timers throttle lsa 0 200 5000
 max-lsa 1000 warning-only
 log-adjacency-changes detail
 area 0 authentication message-digest
 passive-interface default
 no passive-interface Loopback0
 no passive-interface Port-channel1
 no passive-interface Port-channel2
 no passive-interface Port-channel3
 no passive-interface Port-channel4
 no passive-interface Port-channel5
 no passive-interface Port-channel6
 no passive-interface Port-channel7

interface Loopback0
 ip ospf 1 area 0

interface Port-channel1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel2
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel3
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel4
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel5
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel6
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel7
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
end
```

---

### CoreSW2 — Area 0 only

```
conf t
router ospf 1
 router-id 10.255.0.2
 auto-cost reference-bandwidth 10000
 max-metric router-lsa on-startup 60
 timers throttle spf 50 200 5000
 timers throttle lsa 0 200 5000
 max-lsa 1000 warning-only
 log-adjacency-changes detail
 area 0 authentication message-digest
 passive-interface default
 no passive-interface Loopback0
 no passive-interface Port-channel1
 no passive-interface Port-channel2
 no passive-interface Port-channel3
 no passive-interface Port-channel4
 no passive-interface Port-channel5
 no passive-interface Port-channel6
 no passive-interface Port-channel7

interface Loopback0
 ip ospf 1 area 0
interface Port-channel1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel2
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel3
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel4
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel5
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel6
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel7
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
end
```

---

### DistSW1 — Area 0 + Area 1 (totally stubby)

```
conf t
router ospf 1
 router-id 10.255.0.3
 auto-cost reference-bandwidth 10000
 max-metric router-lsa on-startup 60
 timers throttle spf 50 200 5000
 timers throttle lsa 0 200 5000
 max-lsa 1000 warning-only
 log-adjacency-changes detail
 area 0 authentication message-digest
 area 1 authentication message-digest
 area 1 stub no-summary
 area 1 range 10.10.1.0 255.255.255.0
 area 1 range 10.11.1.0 255.255.255.0
 area 1 range 10.12.1.0 255.255.255.0
 area 1 range 10.13.1.0 255.255.255.0
 area 1 range 10.50.1.0 255.255.255.0
 area 1 range 10.51.1.0 255.255.255.0
 area 1 range 10.52.1.0 255.255.255.0
 area 1 range 10.99.1.0 255.255.255.0
 passive-interface default
 no passive-interface Loopback0
 no passive-interface Port-channel1
 no passive-interface Port-channel2
 no passive-interface Port-channel3

interface Loopback0
 ip ospf 1 area 0
interface Port-channel1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel2
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel3
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf cost 10
 ip ospf 1 area 0

! Area 1 SVIs
interface Vlan110
 ip ospf 1 area 1
interface Vlan111
 ip ospf 1 area 1
interface Vlan112
 ip ospf 1 area 1
interface Vlan113
 ip ospf 1 area 1
interface Vlan150
 ip ospf 1 area 1
interface Vlan151
 ip ospf 1 area 1
interface Vlan152
 ip ospf 1 area 1
interface Vlan199
 ip ospf 1 area 1
interface Vlan210
 ip ospf 1 area 1
interface Vlan211
 ip ospf 1 area 1
interface Vlan212
 ip ospf 1 area 1
interface Vlan213
 ip ospf 1 area 1
interface Vlan250
 ip ospf 1 area 1
interface Vlan251
 ip ospf 1 area 1
interface Vlan252
 ip ospf 1 area 1
interface Vlan299
 ip ospf 1 area 1
end
```

---

### DistSW2 — Area 0 + Area 2 (totally stubby)

```
conf t
router ospf 1
 router-id 10.255.0.4
 auto-cost reference-bandwidth 10000
 max-metric router-lsa on-startup 60
 timers throttle spf 50 200 5000
 timers throttle lsa 0 200 5000
 max-lsa 1000 warning-only
 log-adjacency-changes detail
 area 0 authentication message-digest
 area 2 authentication message-digest
 area 2 stub no-summary
 area 2 range 10.10.2.0 255.255.255.0
 area 2 range 10.11.2.0 255.255.255.0
 area 2 range 10.12.2.0 255.255.255.0
 area 2 range 10.13.2.0 255.255.255.0
 area 2 range 10.50.2.0 255.255.255.0
 area 2 range 10.51.2.0 255.255.255.0
 area 2 range 10.52.2.0 255.255.255.0
 area 2 range 10.99.2.0 255.255.255.0
 passive-interface default
 no passive-interface Loopback0
 no passive-interface Port-channel1
 no passive-interface Port-channel2
 no passive-interface Port-channel3

interface Loopback0
 ip ospf 1 area 0
interface Port-channel1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel2
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel3
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf cost 10
 ip ospf 1 area 0

interface Vlan110
 ip ospf 1 area 2
interface Vlan111
 ip ospf 1 area 2
interface Vlan112
 ip ospf 1 area 2
interface Vlan113
 ip ospf 1 area 2
interface Vlan150
 ip ospf 1 area 2
interface Vlan151
 ip ospf 1 area 2
interface Vlan152
 ip ospf 1 area 2
interface Vlan199
 ip ospf 1 area 2
interface Vlan210
 ip ospf 1 area 2
interface Vlan211
 ip ospf 1 area 2
interface Vlan212
 ip ospf 1 area 2
interface Vlan213
 ip ospf 1 area 2
interface Vlan250
 ip ospf 1 area 2
interface Vlan251
 ip ospf 1 area 2
interface Vlan252
 ip ospf 1 area 2
interface Vlan299
 ip ospf 1 area 2
end
```

---

### DistSW3 — Area 0 + Area 3 (totally stubby)

```
conf t
router ospf 1
 router-id 10.255.0.5
 auto-cost reference-bandwidth 10000
 max-metric router-lsa on-startup 60
 timers throttle spf 50 200 5000
 timers throttle lsa 0 200 5000
 max-lsa 1000 warning-only
 log-adjacency-changes detail
 area 0 authentication message-digest
 area 3 authentication message-digest
 area 3 stub no-summary
 area 3 range 10.10.3.0 255.255.255.0
 area 3 range 10.11.3.0 255.255.255.0
 area 3 range 10.12.3.0 255.255.255.0
 area 3 range 10.13.3.0 255.255.255.0
 area 3 range 10.50.3.0 255.255.255.0
 area 3 range 10.51.3.0 255.255.255.0
 area 3 range 10.52.3.0 255.255.255.0
 area 3 range 10.99.3.0 255.255.255.0
 passive-interface default
 no passive-interface Loopback0
 no passive-interface Port-channel1
 no passive-interface Port-channel2
 no passive-interface Port-channel3

interface Loopback0
 ip ospf 1 area 0
interface Port-channel1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel2
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel3
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf cost 10
 ip ospf 1 area 0

interface Vlan310
 ip ospf 1 area 3
interface Vlan311
 ip ospf 1 area 3
interface Vlan312
 ip ospf 1 area 3
interface Vlan313
 ip ospf 1 area 3
interface Vlan350
 ip ospf 1 area 3
interface Vlan351
 ip ospf 1 area 3
interface Vlan352
 ip ospf 1 area 3
interface Vlan399
 ip ospf 1 area 3
interface Vlan410
 ip ospf 1 area 3
interface Vlan411
 ip ospf 1 area 3
interface Vlan412
 ip ospf 1 area 3
interface Vlan413
 ip ospf 1 area 3
interface Vlan450
 ip ospf 1 area 3
interface Vlan451
 ip ospf 1 area 3
interface Vlan452
 ip ospf 1 area 3
interface Vlan499
 ip ospf 1 area 3
end
```

---

### DistSW4 — Area 0 + Area 4 (totally stubby)

```
conf t
router ospf 1
 router-id 10.255.0.6
 auto-cost reference-bandwidth 10000
 max-metric router-lsa on-startup 60
 timers throttle spf 50 200 5000
 timers throttle lsa 0 200 5000
 max-lsa 1000 warning-only
 log-adjacency-changes detail
 area 0 authentication message-digest
 area 4 authentication message-digest
 area 4 stub no-summary
 area 4 range 10.10.4.0 255.255.255.0
 area 4 range 10.11.4.0 255.255.255.0
 area 4 range 10.12.4.0 255.255.255.0
 area 4 range 10.13.4.0 255.255.255.0
 area 4 range 10.50.4.0 255.255.255.0
 area 4 range 10.51.4.0 255.255.255.0
 area 4 range 10.52.4.0 255.255.255.0
 area 4 range 10.99.4.0 255.255.255.0
 passive-interface default
 no passive-interface Loopback0
 no passive-interface Port-channel1
 no passive-interface Port-channel2
 no passive-interface Port-channel3

interface Loopback0
 ip ospf 1 area 0
interface Port-channel1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel2
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel3
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf cost 10
 ip ospf 1 area 0

interface Vlan310
 ip ospf 1 area 4
interface Vlan311
 ip ospf 1 area 4
interface Vlan312
 ip ospf 1 area 4
interface Vlan313
 ip ospf 1 area 4
interface Vlan350
 ip ospf 1 area 4
interface Vlan351
 ip ospf 1 area 4
interface Vlan352
 ip ospf 1 area 4
interface Vlan399
 ip ospf 1 area 4
interface Vlan410
 ip ospf 1 area 4
interface Vlan411
 ip ospf 1 area 4
interface Vlan412
 ip ospf 1 area 4
interface Vlan413
 ip ospf 1 area 4
interface Vlan450
 ip ospf 1 area 4
interface Vlan451
 ip ospf 1 area 4
interface Vlan452
 ip ospf 1 area 4
interface Vlan499
 ip ospf 1 area 4
end
```

---

### SrvSW1 — Area 0 + Area 5

```
conf t
router ospf 1
 router-id 10.255.0.7
 auto-cost reference-bandwidth 10000
 max-metric router-lsa on-startup 60
 timers throttle spf 50 200 5000
 timers throttle lsa 0 200 5000
 max-lsa 1000 warning-only
 log-adjacency-changes detail
 area 0 authentication message-digest
 area 5 range 10.20.0.0 255.255.255.0
 area 5 range 10.21.0.0 255.255.255.0
 area 5 range 10.30.0.0 255.255.255.0
 area 5 range 10.40.0.0 255.255.255.0
 passive-interface default
 no passive-interface Loopback0
 no passive-interface Port-channel1
 no passive-interface Port-channel2
 no passive-interface Port-channel3

interface Loopback0
 ip ospf 1 area 0
interface Port-channel1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf cost 5
 ip ospf 1 area 0
interface Port-channel2
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel3
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0

interface Vlan20
 ip ospf 1 area 5
interface Vlan21
 ip ospf 1 area 5
interface Vlan30
 ip ospf 1 area 5
interface Vlan40
 ip ospf 1 area 5
end
```

---

### SrvSW2 — Area 0 + Area 5

```
conf t
router ospf 1
 router-id 10.255.0.8
 auto-cost reference-bandwidth 10000
 max-metric router-lsa on-startup 60
 timers throttle spf 50 200 5000
 timers throttle lsa 0 200 5000
 max-lsa 1000 warning-only
 log-adjacency-changes detail
 area 0 authentication message-digest
 area 5 range 10.20.0.0 255.255.255.0
 area 5 range 10.21.0.0 255.255.255.0
 area 5 range 10.30.0.0 255.255.255.0
 area 5 range 10.40.0.0 255.255.255.0
 passive-interface default
 no passive-interface Loopback0
 no passive-interface Port-channel1
 no passive-interface Port-channel2
 no passive-interface Port-channel3

interface Loopback0
 ip ospf 1 area 0
interface Port-channel1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf cost 5
 ip ospf 1 area 0
interface Port-channel2
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
interface Port-channel3
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0

interface Vlan20
 ip ospf 1 area 5
interface Vlan21
 ip ospf 1 area 5
interface Vlan30
 ip ospf 1 area 5
interface Vlan40
 ip ospf 1 area 5
end
```

---

### OSPF Prefix Lists (DistSW1–4)

#### DistSW1

```
conf t
ip prefix-list AREA1-OUT seq 5  permit 10.10.1.0/24
ip prefix-list AREA1-OUT seq 10 permit 10.11.1.0/24
ip prefix-list AREA1-OUT seq 15 permit 10.12.1.0/24
ip prefix-list AREA1-OUT seq 20 permit 10.13.1.0/24
ip prefix-list AREA1-OUT seq 25 permit 10.50.1.0/24
ip prefix-list AREA1-OUT seq 30 permit 10.51.1.0/24
ip prefix-list AREA1-OUT seq 35 permit 10.52.1.0/24
ip prefix-list AREA1-OUT seq 40 permit 10.99.1.0/24
ip prefix-list AREA1-OUT seq 45 deny 0.0.0.0/0 le 32
router ospf 1
 distribute-list prefix AREA1-OUT out Port-channel1
 distribute-list prefix AREA1-OUT out Port-channel2
end
```

#### DistSW2

```
conf t
ip prefix-list AREA2-OUT seq 5  permit 10.10.2.0/24
ip prefix-list AREA2-OUT seq 10 permit 10.11.2.0/24
ip prefix-list AREA2-OUT seq 15 permit 10.12.2.0/24
ip prefix-list AREA2-OUT seq 20 permit 10.13.2.0/24
ip prefix-list AREA2-OUT seq 25 permit 10.50.2.0/24
ip prefix-list AREA2-OUT seq 30 permit 10.51.2.0/24
ip prefix-list AREA2-OUT seq 35 permit 10.52.2.0/24
ip prefix-list AREA2-OUT seq 40 permit 10.99.2.0/24
ip prefix-list AREA2-OUT seq 45 deny 0.0.0.0/0 le 32
router ospf 1
 distribute-list prefix AREA2-OUT out Port-channel1
 distribute-list prefix AREA2-OUT out Port-channel2
end
```

#### DistSW3

```
conf t
ip prefix-list AREA3-OUT seq 5  permit 10.10.3.0/24
ip prefix-list AREA3-OUT seq 10 permit 10.11.3.0/24
ip prefix-list AREA3-OUT seq 15 permit 10.12.3.0/24
ip prefix-list AREA3-OUT seq 20 permit 10.13.3.0/24
ip prefix-list AREA3-OUT seq 25 permit 10.50.3.0/24
ip prefix-list AREA3-OUT seq 30 permit 10.51.3.0/24
ip prefix-list AREA3-OUT seq 35 permit 10.52.3.0/24
ip prefix-list AREA3-OUT seq 40 permit 10.99.3.0/24
ip prefix-list AREA3-OUT seq 45 deny 0.0.0.0/0 le 32
router ospf 1
 distribute-list prefix AREA3-OUT out Port-channel1
 distribute-list prefix AREA3-OUT out Port-channel2
end
```

#### DistSW4

```
conf t
ip prefix-list AREA4-OUT seq 5  permit 10.10.4.0/24
ip prefix-list AREA4-OUT seq 10 permit 10.11.4.0/24
ip prefix-list AREA4-OUT seq 15 permit 10.12.4.0/24
ip prefix-list AREA4-OUT seq 20 permit 10.13.4.0/24
ip prefix-list AREA4-OUT seq 25 permit 10.50.4.0/24
ip prefix-list AREA4-OUT seq 30 permit 10.51.4.0/24
ip prefix-list AREA4-OUT seq 35 permit 10.52.4.0/24
ip prefix-list AREA4-OUT seq 40 permit 10.99.4.0/24
ip prefix-list AREA4-OUT seq 45 deny 0.0.0.0/0 le 32
router ospf 1
 distribute-list prefix AREA4-OUT out Port-channel1
 distribute-list prefix AREA4-OUT out Port-channel2
end
```

---

### OSPF Verification

```
show ip ospf neighbor
! All should be FULL

show ip ospf | include Reference
! 10000 on all 8 switches

show ip ospf interface brief
! Verify area assignments

show ip route ospf
! Verify inter-area routes
```

---

*HORUS — UTCNBOGYOU Enterprise Network — Section B: Layer 3 Routing*
*Phases 6–10 · Each phase contains ONLY its own commands*
*`ip helper-address` moved to DHCP phase (Section C)*
*v21 Final — May 2026*
