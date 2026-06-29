# HORUS Project — UTCNBOGYOU Enterprise Network
> *An AI-Powered Enterprise Network Architecture with Protocol-Level Micro-Segmentation and XGBoost-Based Intrusion Detection*

---

# HORUS — UTCNBOGYOU Enterprise Network — Port Map & IP Map

**Complete physical port mapping + IP addressing for all 21 switches + 9 VMs**

---

# PART 1 — PHYSICAL PORT MAP

## All switches have e0/0 through e3/3 (16 ports)

---

## CoreSW1 — All 16 ports active (7 Port-Channels)

| Port | Type | Remote Device | Remote Port | Po | Notes |
|------|------|---------------|-------------|-----|-------|
| e0/0 | L3 | DistSW1 | e0/2 | Po2 | |
| e0/1 | L3 | DistSW1 | e0/3 | Po2 | |
| e0/2 | L3 | DistSW2 | e0/0 | Po3 | |
| e0/3 | L3 | DistSW2 | e0/1 | Po3 | |
| e1/0 | L3 | DistSW3 | e0/2 | Po4 | |
| e1/1 | L3 | DistSW3 | e0/3 | Po4 | |
| e1/2 | L3 | DistSW4 | e0/2 | Po5 | |
| e1/3 | L3 | DistSW4 | e0/3 | Po5 | |
| e2/0 | L3 | CoreSW2 | e2/0 | Po1 | 4-link |
| e2/1 | L3 | CoreSW2 | e2/1 | Po1 | 4-link |
| e2/2 | L3 | CoreSW2 | e2/2 | Po1 | 4-link |
| e2/3 | L3 | CoreSW2 | e2/3 | Po1 | 4-link |
| e3/0 | L3 | SrvSW1 | e0/0 | Po6 | |
| e3/1 | L3 | SrvSW1 | e0/1 | Po6 | |
| e3/2 | L3 | SrvSW2 | e0/2 | Po7 | |
| e3/3 | L3 | SrvSW2 | e0/3 | Po7 | |

---

## CoreSW2 — All 16 ports active (7 Port-Channels)

| Port | Type | Remote Device | Remote Port | Po | Notes |
|------|------|---------------|-------------|-----|-------|
| e0/0 | L3 | DistSW3 | e0/0 | Po2 | |
| e0/1 | L3 | DistSW3 | e0/1 | Po2 | |
| e0/2 | L3 | DistSW4 | e0/2 | Po3 | |
| e0/3 | L3 | DistSW4 | e0/3 | Po3 | |
| e1/0 | L3 | DistSW1 | e0/0 | Po4 | |
| e1/1 | L3 | DistSW1 | e0/1 | Po4 | |
| e1/2 | L3 | DistSW2 | e0/2 | Po5 | |
| e1/3 | L3 | DistSW2 | e0/3 | Po5 | |
| e2/0 | L3 | CoreSW1 | e2/0 | Po1 | 4-link |
| e2/1 | L3 | CoreSW1 | e2/1 | Po1 | 4-link |
| e2/2 | L3 | CoreSW1 | e2/2 | Po1 | 4-link |
| e2/3 | L3 | CoreSW1 | e2/3 | Po1 | 4-link |
| e3/0 | L3 | SrvSW2 | e0/0 | Po6 | |
| e3/1 | L3 | SrvSW2 | e0/1 | Po6 | |
| e3/2 | L3 | SrvSW1 | e0/2 | Po7 | |
| e3/3 | L3 | SrvSW1 | e0/3 | Po7 | |

---

## DistSW1 — 12 active, 4 blackhole (e3/0-3)

| Port | Type | Remote Device | Remote Port | Po / VLAN | Notes |
|------|------|---------------|-------------|-----------|-------|
| e0/0 | L3 | CoreSW2 | e1/0 | Po1 | |
| e0/1 | L3 | CoreSW2 | e1/1 | Po1 | |
| e0/2 | L3 | CoreSW1 | e0/0 | Po2 | |
| e0/3 | L3 | CoreSW1 | e0/1 | Po2 | |
| e1/0 | Trunk | AccSW4 | e0/1 | B2 cross | |
| e1/1 | Trunk | AccSW5 | e0/1 | B2 cross | |
| e1/2 | Trunk | AccSW6 | e0/1 | B2 cross | |
| e1/3 | L3 | DistSW2 | e1/3 | Po3 | inter-dist |
| e2/0 | Trunk | AccSW1 | e0/0 | B1 primary | |
| e2/1 | Trunk | AccSW2 | e0/0 | B1 primary | |
| e2/2 | Trunk | AccSW3 | e0/0 | B1 primary | |
| e2/3 | L3 | DistSW2 | e2/3 | Po3 | inter-dist |
| e3/0-3 | — | — | — | 999 | Blackhole |

---

## DistSW2 — 12 active, 4 blackhole (e3/0-3)

| Port | Type | Remote Device | Remote Port | Po / VLAN | Notes |
|------|------|---------------|-------------|-----------|-------|
| e0/0 | L3 | CoreSW1 | e0/2 | Po1 | |
| e0/1 | L3 | CoreSW1 | e0/3 | Po1 | |
| e0/2 | L3 | CoreSW2 | e1/2 | Po2 | |
| e0/3 | L3 | CoreSW2 | e1/3 | Po2 | |
| e1/0 | Trunk | AccSW1 | e0/1 | B1 cross | |
| e1/1 | Trunk | AccSW2 | e0/1 | B1 cross | |
| e1/2 | Trunk | AccSW3 | e0/1 | B1 cross | |
| e1/3 | L3 | DistSW1 | e1/3 | Po3 | inter-dist |
| e2/0 | Trunk | AccSW4 | e0/0 | B2 primary | |
| e2/1 | Trunk | AccSW5 | e0/0 | B2 primary | |
| e2/2 | Trunk | AccSW6 | e0/0 | B2 primary | |
| e2/3 | L3 | DistSW1 | e2/3 | Po3 | inter-dist |
| e3/0-3 | — | — | — | 999 | Blackhole |

---

## DistSW3 — 12 active, 4 blackhole (e3/0-3)

| Port | Type | Remote Device | Remote Port | Po / VLAN | Notes |
|------|------|---------------|-------------|-----------|-------|
| e0/0 | L3 | CoreSW2 | e0/0 | Po1 | |
| e0/1 | L3 | CoreSW2 | e0/1 | Po1 | |
| e0/2 | L3 | CoreSW1 | e1/0 | Po2 | |
| e0/3 | L3 | CoreSW1 | e1/1 | Po2 | |
| e1/0 | Trunk | AccSW10 | e0/1 | B4 cross | |
| e1/1 | Trunk | AccSW11 | e0/1 | B4 cross | |
| e1/2 | Trunk | AccSW12 | e0/1 | B4 cross | |
| e1/3 | L3 | DistSW4 | e2/2 | Po3 | inter-dist |
| e2/0 | Trunk | AccSW7 | e0/0 | B3 primary | |
| e2/1 | Trunk | AccSW8 | e0/0 | B3 primary | |
| e2/2 | Trunk | AccSW9 | e0/0 | B3 primary | |
| e2/3 | L3 | DistSW4 | e2/3 | Po3 | inter-dist |
| e3/0-3 | — | — | — | 999 | Blackhole |

---

## DistSW4 — 12 active, 4 blackhole (e3/0-3)

| Port | Type | Remote Device | Remote Port | Po / VLAN | Notes |
|------|------|---------------|-------------|-----------|-------|
| e0/0 | L3 | CoreSW2 | e0/2 | Po1 | |
| e0/1 | L3 | CoreSW2 | e0/3 | Po1 | |
| e0/2 | L3 | CoreSW1 | e1/2 | Po2 | |
| e0/3 | L3 | CoreSW1 | e1/3 | Po2 | |
| e1/0 | Trunk | AccSW7 | e0/1 | B3 cross | |
| e1/1 | Trunk | AccSW8 | e0/1 | B3 cross | |
| e1/2 | Trunk | AccSW9 | e0/1 | B3 cross | |
| e1/3 | Trunk | AccSW12 | e0/0 | B4 primary | |
| e2/0 | Trunk | AccSW11 | e0/0 | B4 primary | |
| e2/1 | Trunk | AccSW10 | e0/0 | B4 primary | |
| e2/2 | L3 | DistSW3 | e1/3 | Po3 | inter-dist |
| e2/3 | L3 | DistSW3 | e2/3 | Po3 | inter-dist |
| e3/0-3 | — | — | — | 999 | Blackhole |

---

## SrvSW1 — 10 active, 6 blackhole (e1/2-3, e3/0-3)

| Port | Type | Remote Device | Remote Port | Po / VLAN | Notes |
|------|------|---------------|-------------|-----------|-------|
| e0/0 | L3 | CoreSW1 | e3/0 | Po2 | |
| e0/1 | L3 | CoreSW1 | e3/1 | Po2 | |
| e0/2 | L3 | CoreSW2 | e3/2 | Po3 | |
| e0/3 | L3 | CoreSW2 | e3/3 | Po3 | |
| e1/0 | L3 | SrvSW2 | e1/0 | Po1 | inter-server |
| e1/1 | L3 | SrvSW2 | e1/1 | Po1 | inter-server |
| e1/2-3 | — | — | — | 999 | Blackhole |
| e2/0 | Access | App-Server | eth0 | VLAN 20 | 10.20.0.10 |
| e2/1 | Access | File-Server | eth0 | VLAN 21 | 10.21.0.10 |
| e2/2 | Access | App-Server-Bkp | eth0 | VLAN 20 | 10.20.0.11 |
| e2/3 | Trunk | SW-Sec-Mgmt | e0/0 | Primary | |
| e3/0-3 | — | — | — | 999 | Blackhole |

---

## SrvSW2 — 10 active, 6 blackhole (e1/2-3, e3/0-3)

| Port | Type | Remote Device | Remote Port | Po / VLAN | Notes |
|------|------|---------------|-------------|-----------|-------|
| e0/0 | L3 | CoreSW2 | e3/0 | Po2 | |
| e0/1 | L3 | CoreSW2 | e3/1 | Po2 | |
| e0/2 | L3 | CoreSW1 | e3/2 | Po3 | |
| e0/3 | L3 | CoreSW1 | e3/3 | Po3 | |
| e1/0 | L3 | SrvSW1 | e1/0 | Po1 | inter-server |
| e1/1 | L3 | SrvSW1 | e1/1 | Po1 | inter-server |
| e1/2-3 | — | — | — | 999 | Blackhole |
| e2/0 | Access | Database-Server | eth0 | VLAN 30 | 10.30.0.10 |
| e2/1 | Access | File-Server-Bkp | eth0 | VLAN 21 | 10.21.0.11 |
| e2/2 | Trunk | SW-Sec-Mgmt | e0/1 | Secondary | |
| e2/3 | Access | DNS-Server | eth0 | VLAN 20 | 10.20.0.20 |
| e3/0-3 | — | — | — | 999 | Blackhole |

---

## SW-Security-Mgmt — 5 active, 11 blackhole (v21 updated)

| Port | Type | Remote Device | Remote Port | VLAN | Notes |
|------|------|---------------|-------------|------|-------|
| e0/0 | Trunk | SrvSW1 | e2/3 | Primary | |
| e0/1 | Trunk | SrvSW2 | e2/2 | Secondary | |
| e0/2 | Access | IDS (ens3) | eth0 | 40 | 10.40.0.10 mgmt + RSPAN Sess 2 |
| e0/3 | Access | IDS (ens4) | eth1 | 100 | RSPAN Session 1 destination |
| e1/0 | Access | PA-VM mgmt | mgmt | 40 | 10.40.0.70 + RSPAN Sess 2 |
| e1/1 | — | — | — | 999 | Blackhole (was FTDv-MGMT) |
| e1/2 | — | — | — | 999 | Blackhole |
| e1/3 | — | — | — | 999 | Blackhole (was TACACS) |
| e2/0 | — | — | — | 999 | Blackhole (was RADIUS) |
| e2/1-3 | — | — | — | 999 | Blackhole |
| e3/0-3 | — | — | — | 999 | Blackhole |

---

## Access Switches — 5 active, 11 blackhole each

### Trunk Connections

| Switch | e0/0 (Primary) | e0/1 (Cross-connect) |
|--------|---------------|---------------------|
| AccSW1 | DistSW1 e2/0 | DistSW2 e1/0 |
| AccSW2 | DistSW1 e2/1 | DistSW2 e1/1 |
| AccSW3 | DistSW1 e2/2 | DistSW2 e1/2 |
| AccSW4 | DistSW2 e2/0 | DistSW1 e1/0 |
| AccSW5 | DistSW2 e2/1 | DistSW1 e1/1 |
| AccSW6 | DistSW2 e2/2 | DistSW1 e1/2 |
| AccSW7 | DistSW3 e2/0 | DistSW4 e1/0 |
| AccSW8 | DistSW3 e2/1 | DistSW4 e1/1 |
| AccSW9 | DistSW3 e2/2 | DistSW4 e1/2 |
| AccSW10 | DistSW4 e2/1 | DistSW3 e1/0 |
| AccSW11 | DistSW4 e2/0 | DistSW3 e1/1 |
| AccSW12 | DistSW4 e1/3 | DistSW3 e1/2 |

### VPC Port Assignments

| Switch | e0/2 (VLAN) | e0/3 (VLAN) | e1/0 (VLAN) | Blackhole |
|--------|-------------|-------------|-------------|-----------|
| AccSW1 | 110 General | 111 Finance | 112 HR | e1/1-3, e2/0-3, e3/0-3 |
| AccSW2 | 113 IT-Admin | 150 VoIP | 151 Guest | e1/1-3, e2/0-3, e3/0-3 |
| AccSW3 | 152 IoT | 110 General | 111 Finance | e1/1-3, e2/0-3, e3/0-3 |
| AccSW4 | 252 IoT | 210 General | 211 Finance | e1/1-3, e2/0-3, e3/0-3 |
| AccSW5 | 213 IT-Admin | 250 VoIP | 251 Guest | e1/1-3, e2/0-3, e3/0-3 |
| AccSW6 | 210 General | 211 Finance | 212 HR | e1/1-3, e2/0-3, e3/0-3 |
| AccSW7 | 310 General | 311 Finance | 312 HR | e1/1-3, e2/0-3, e3/0-3 |
| AccSW8 | 313 IT-Admin | 350 VoIP | 351 Guest | e1/1-3, e2/0-3, e3/0-3 |
| AccSW9 | 352 IoT | 310 General | 311 Finance | e1/1-3, e2/0-3, e3/0-3 |
| AccSW10 | 410 General | 411 Finance | 412 HR | e1/1-3, e2/0-3, e3/0-3 |
| AccSW11 | 413 IT-Admin | 450 VoIP | 451 Guest | e1/1-3, e2/0-3, e3/0-3 |
| AccSW12 | 452 IoT | 410 General | 411 Finance | e1/1-3, e2/0-3, e3/0-3 |

---

## Blackhole Summary

| Switch | Blackhole Ports | Count |
|--------|----------------|-------|
| CoreSW1 | None | 0 |
| CoreSW2 | None | 0 |
| DistSW1-4 | e3/0-3 | 4 |
| SrvSW1-2 | e1/2-3, e3/0-3 | 6 |
| SW-Sec-Mgmt | e1/0-2, e2/1-3, e3/0-3 | 10 |
| AccSW1-12 | e1/1-3, e2/0-3, e3/0-3 | 11 |

---

# PART 2 — L3 PORT-CHANNEL IP MAP

## Core-to-Core

| Link | Local | Local IP | Remote | Remote IP | Subnet |
|------|-------|----------|--------|-----------|--------|
| Po1 | CoreSW1 | 10.0.0.1 | CoreSW2 | 10.0.0.2 | /30 |

## Core-to-Distribution

| Link | Local | Local IP | Remote | Remote IP | Subnet |
|------|-------|----------|--------|-----------|--------|
| CSW1 Po2 | CoreSW1 | 10.0.1.1 | DistSW1 Po2 | 10.0.1.2 | /30 |
| CSW1 Po3 | CoreSW1 | 10.0.2.1 | DistSW2 Po1 | 10.0.2.2 | /30 |
| CSW1 Po4 | CoreSW1 | 10.0.3.1 | DistSW3 Po2 | 10.0.3.2 | /30 |
| CSW1 Po5 | CoreSW1 | 10.0.4.1 | DistSW4 Po2 | 10.0.4.2 | /30 |
| CSW2 Po4 | CoreSW2 | 10.0.5.1 | DistSW1 Po1 | 10.0.5.2 | /30 |
| CSW2 Po5 | CoreSW2 | 10.0.6.1 | DistSW2 Po2 | 10.0.6.2 | /30 |
| CSW2 Po2 | CoreSW2 | 10.0.7.1 | DistSW3 Po1 | 10.0.7.2 | /30 |
| CSW2 Po3 | CoreSW2 | 10.0.8.1 | DistSW4 Po1 | 10.0.8.2 | /30 |

## Inter-Distribution

| Link | Local | Local IP | Remote | Remote IP | Subnet | Cost |
|------|-------|----------|--------|-----------|--------|------|
| DSW1-2 Po3 | DistSW1 | 10.0.10.1 | DistSW2 | 10.0.10.2 | /30 | 10 |
| DSW3-4 Po3 | DistSW3 | 10.0.11.1 | DistSW4 | 10.0.11.2 | /30 | 10 |

## Core-to-Server

| Link | Local | Local IP | Remote | Remote IP | Subnet |
|------|-------|----------|--------|-----------|--------|
| CSW1 Po6 | CoreSW1 | 10.0.20.1 | SrvSW1 Po2 | 10.0.20.2 | /30 |
| CSW2 Po6 | CoreSW2 | 10.0.21.1 | SrvSW2 Po2 | 10.0.21.2 | /30 |
| CSW2 Po7 | CoreSW2 | 10.0.23.1 | SrvSW1 Po3 | 10.0.23.2 | /30 |
| CSW1 Po7 | CoreSW1 | 10.0.24.1 | SrvSW2 Po3 | 10.0.24.2 | /30 |

## Inter-Server

| Link | Local | Local IP | Remote | Remote IP | Subnet | Cost |
|------|-------|----------|--------|-----------|--------|------|
| SSW1-2 Po1 | SrvSW1 | 10.0.22.1 | SrvSW2 | 10.0.22.2 | /30 | 5 |

---

# PART 3 — LOOPBACK IP MAP

| Device | Loopback0 | OSPF Area |
|--------|-----------|-----------|
| CoreSW1 | 10.255.0.1/32 | 0 |
| CoreSW2 | 10.255.0.2/32 | 0 |
| DistSW1 | 10.255.0.3/32 | 0 |
| DistSW2 | 10.255.0.4/32 | 0 |
| DistSW3 | 10.255.0.5/32 | 0 |
| DistSW4 | 10.255.0.6/32 | 0 |
| SrvSW1 | 10.255.0.7/32 | 0 |
| SrvSW2 | 10.255.0.8/32 | 0 |

---

# PART 4 — SVI / VLAN IP MAP

## Server VLANs

| VLAN | Name | Subnet | SrvSW1 (.252) | SrvSW2 (.253) | HSRP VIP (.1) |
|------|------|--------|--------------|--------------|---------------|
| 20 | App-Servers | 10.20.0.0/24 | 10.20.0.252 | 10.20.0.253 | 10.20.0.1 |
| 21 | File-Servers | 10.21.0.0/24 | 10.21.0.252 | 10.21.0.253 | 10.21.0.1 |
| 30 | Database | 10.30.0.0/24 | 10.30.0.252 | 10.30.0.253 | 10.30.0.1 |
| 40 | Security | 10.40.0.0/24 | 10.40.0.252 | 10.40.0.253 | 10.40.0.1 |

## Building 1 VLANs (DistSW1 active .1 / DistSW2 standby .2)

| VLAN | Name | Subnet | Active (.1) | Standby (.2) | HSRP VIP (.254) |
|------|------|--------|-------------|--------------|-----------------|
| 110 | General-Users-B1 | 10.10.1.0/24 | 10.10.1.1 | 10.10.1.2 | 10.10.1.254 |
| 111 | Finance-B1 | 10.11.1.0/24 | 10.11.1.1 | 10.11.1.2 | 10.11.1.254 |
| 112 | HR-B1 | 10.12.1.0/24 | 10.12.1.1 | 10.12.1.2 | 10.12.1.254 |
| 113 | IT-Admin-B1 | 10.13.1.0/24 | 10.13.1.1 | 10.13.1.2 | 10.13.1.254 |
| 150 | VoIP-B1 | 10.50.1.0/24 | 10.50.1.1 | 10.50.1.2 | 10.50.1.254 |
| 151 | Guest-WiFi-B1 | 10.51.1.0/24 | 10.51.1.1 | 10.51.1.2 | 10.51.1.254 |
| 152 | IoT-B1 | 10.52.1.0/24 | 10.52.1.1 | 10.52.1.2 | 10.52.1.254 |
| 199 | Management-B1 | 10.99.1.0/24 | 10.99.1.1 | 10.99.1.2 | 10.99.1.254 |

## Building 2 VLANs (DistSW2 active .1 / DistSW1 standby .2)

| VLAN | Name | Subnet | Active (.1) | Standby (.2) | HSRP VIP (.254) |
|------|------|--------|-------------|--------------|-----------------|
| 210 | General-Users-B2 | 10.10.2.0/24 | 10.10.2.1 | 10.10.2.2 | 10.10.2.254 |
| 211 | Finance-B2 | 10.11.2.0/24 | 10.11.2.1 | 10.11.2.2 | 10.11.2.254 |
| 212 | HR-B2 | 10.12.2.0/24 | 10.12.2.1 | 10.12.2.2 | 10.12.2.254 |
| 213 | IT-Admin-B2 | 10.13.2.0/24 | 10.13.2.1 | 10.13.2.2 | 10.13.2.254 |
| 250 | VoIP-B2 | 10.50.2.0/24 | 10.50.2.1 | 10.50.2.2 | 10.50.2.254 |
| 251 | Guest-WiFi-B2 | 10.51.2.0/24 | 10.51.2.1 | 10.51.2.2 | 10.51.2.254 |
| 252 | IoT-B2 | 10.52.2.0/24 | 10.52.2.1 | 10.52.2.2 | 10.52.2.254 |
| 299 | Management-B2 | 10.99.2.0/24 | 10.99.2.1 | 10.99.2.2 | 10.99.2.254 |

## Building 3 VLANs (DistSW3 active .1 / DistSW4 standby .2)

| VLAN | Name | Subnet | Active (.1) | Standby (.2) | HSRP VIP (.254) |
|------|------|--------|-------------|--------------|-----------------|
| 310 | General-Users-B3 | 10.10.3.0/24 | 10.10.3.1 | 10.10.3.2 | 10.10.3.254 |
| 311 | Finance-B3 | 10.11.3.0/24 | 10.11.3.1 | 10.11.3.2 | 10.11.3.254 |
| 312 | HR-B3 | 10.12.3.0/24 | 10.12.3.1 | 10.12.3.2 | 10.12.3.254 |
| 313 | IT-Admin-B3 | 10.13.3.0/24 | 10.13.3.1 | 10.13.3.2 | 10.13.3.254 |
| 350 | VoIP-B3 | 10.50.3.0/24 | 10.50.3.1 | 10.50.3.2 | 10.50.3.254 |
| 351 | Guest-WiFi-B3 | 10.51.3.0/24 | 10.51.3.1 | 10.51.3.2 | 10.51.3.254 |
| 352 | IoT-B3 | 10.52.3.0/24 | 10.52.3.1 | 10.52.3.2 | 10.52.3.254 |
| 399 | Management-B3 | 10.99.3.0/24 | 10.99.3.1 | 10.99.3.2 | 10.99.3.254 |

## Building 4 VLANs (DistSW4 active .1 / DistSW3 standby .2)

| VLAN | Name | Subnet | Active (.1) | Standby (.2) | HSRP VIP (.254) |
|------|------|--------|-------------|--------------|-----------------|
| 410 | General-Users-B4 | 10.10.4.0/24 | 10.10.4.1 | 10.10.4.2 | 10.10.4.254 |
| 411 | Finance-B4 | 10.11.4.0/24 | 10.11.4.1 | 10.11.4.2 | 10.11.4.254 |
| 412 | HR-B4 | 10.12.4.0/24 | 10.12.4.1 | 10.12.4.2 | 10.12.4.254 |
| 413 | IT-Admin-B4 | 10.13.4.0/24 | 10.13.4.1 | 10.13.4.2 | 10.13.4.254 |
| 450 | VoIP-B4 | 10.50.4.0/24 | 10.50.4.1 | 10.50.4.2 | 10.50.4.254 |
| 451 | Guest-WiFi-B4 | 10.51.4.0/24 | 10.51.4.1 | 10.51.4.2 | 10.51.4.254 |
| 452 | IoT-B4 | 10.52.4.0/24 | 10.52.4.1 | 10.52.4.2 | 10.52.4.254 |
| 499 | Management-B4 | 10.99.4.0/24 | 10.99.4.1 | 10.99.4.2 | 10.99.4.254 |

---

# PART 5 — VM / SERVER IP MAP

## Server VMs (Alpine Linux)

| Server | IP | VLAN | Subnet | Gateway | Switch Port |
|--------|----|------|--------|---------|-------------|
| App-Server (Primary DHCP) | 10.20.0.10 | 20 | /24 | 10.20.0.252 | SrvSW1 e2/0 |
| App-Server-Bkp (Secondary DHCP) | 10.20.0.11 | 20 | /24 | 10.20.0.252 | SrvSW1 e2/2 |
| DNS-Server | 10.20.0.20 | 20 | /24 | 10.20.0.253 | SrvSW2 e2/3 |
| File-Server (FTP) | 10.21.0.10 | 21 | /24 | 10.21.0.252 | SrvSW1 e2/1 |
| File-Server-Bkp | 10.21.0.11 | 21 | /24 | 10.21.0.252 | SrvSW2 e2/1 |
| Database-Server (MariaDB) | 10.30.0.10 | 30 | /24 | 10.30.0.252 | SrvSW2 e2/0 |
| TACACS Server | 10.40.0.60 | 40 | /24 | 10.40.0.252 | SW-Sec e1/3 |
| RADIUS Server | 10.40.0.61 | 40 | /24 | 10.40.0.252 | SW-Sec e2/0 |

## IDS VM (Ubuntu Desktop — 2 NICs)

| NIC | IP | VLAN | Purpose | Switch Port |
|-----|----|------|---------|-------------|
| ens3 | 10.40.0.10 | 40 | Management + Syslog/NetFlow/SNMP + internet via the campus network | SW-Sec e0/2 |
| ens4 | none | 100 | RSPAN mirror (promiscuous) | SW-Sec e0/3 |

> **v21+ (2026-06-29):** the direct cloud NIC `ens5` (192.168.199.10) was **removed**. The IDS and the **Kali** attacker host now reach the internet **through the campus network** (default route via the Security SVI gateway 10.40.0.252 → IntFW → PA-VM → dual-ISP edge), so their traffic is ordinary, monitored traffic instead of an out-of-band cloud link.

## Kali Attacker VM (attack generation / detection validation)

| NIC | IP | VLAN | Purpose | Switch Port |
|-----|----|------|---------|-------------|
| eth0 | 10.13.1.x (DHCP) | 113 (IT-Admin-B1) | Launches attacks across the campus to validate IDS detection | AccSW2 IT-Admin access port |

> Kali is attached to the **IT-Admin segment** (VLAN 113, `10.13.1.0/24`) so that its
> attack traffic traverses the campus core and the server-uplink choke point, where
> RSPAN mirrors it to the IDS. This lets the hierarchical model be exercised end to end
> on live attack flows (the original purpose of placing Kali on the admin VLAN).
> Like the IDS, Kali now reaches the internet **through the campus network**, not via a
> direct cloud NIC — so its tooling/update traffic is also monitored.

---

# PART 6 — ACCESS SWITCH MANAGEMENT IPs

| Switch | VLAN | IP | Default Gateway |
|--------|------|----|-----------------|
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
| SW-Sec-Mgmt | 40 | 10.40.0.50 | 10.40.0.252 |

---

# PART 7 — DHCP RANGES

| VLAN | Subnet | Primary (.20–.110) | Secondary (.111–.200) | Gateway | DNS |
|------|--------|--------------------|-----------------------|---------|-----|
| 110 | 10.10.1.0/24 | .20–.110 | .111–.200 | .254 | 10.20.0.20 |
| 111 | 10.11.1.0/24 | .20–.110 | .111–.200 | .254 | 10.20.0.20 |
| 112 | 10.12.1.0/24 | .20–.110 | .111–.200 | .254 | 10.20.0.20 |
| 113 | 10.13.1.0/24 | .20–.110 | .111–.200 | .254 | 10.20.0.20 |
| 150 | 10.50.1.0/24 | .20–.110 | .111–.200 | .254 | 10.20.0.20 |
| 151 | 10.51.1.0/24 | .20–.110 | .111–.200 | .254 | 10.20.0.20 |
| 152 | 10.52.1.0/24 | .20–.110 | .111–.200 | .254 | 10.20.0.20 |
| 210–252 | 10.x.2.0/24 | .20–.110 | .111–.200 | .254 | 10.20.0.20 |
| 310–352 | 10.x.3.0/24 | .20–.110 | .111–.200 | .254 | 10.20.0.20 |
| 410–452 | 10.x.4.0/24 | .20–.110 | .111–.200 | .254 | 10.20.0.20 |

> Primary DHCP: 10.20.0.10 · Secondary DHCP: 10.20.0.11

---

# PART 8 — OSPF AREA MAP

| Area | Type | ABR(s) | Subnets |
|------|------|--------|---------|
| 0 | Backbone | CoreSW1, CoreSW2 | All point-to-point links + Loopbacks |
| 1 | Totally Stubby | DistSW1 | B1+B2 VLANs (10.10.1-2, 10.11.1-2, ...) |
| 2 | Totally Stubby | DistSW2 | B1+B2 VLANs (same subnets, different ABR) |
| 3 | Totally Stubby | DistSW3 | B3+B4 VLANs (10.10.3-4, 10.11.3-4, ...) |
| 4 | Totally Stubby | DistSW4 | B3+B4 VLANs (same subnets, different ABR) |
| 5 | Normal | SrvSW1, SrvSW2 | Server VLANs (10.20, 10.21, 10.30, 10.40) |

---

# PART 9 — NTP HIERARCHY

```
Stratum 3:  CoreSW1 (10.255.0.1) — ntp master 3
     |
Stratum 4:  CoreSW2 (10.255.0.2)     → 10.255.0.1
            DistSW1 (10.255.0.3)     → 10.255.0.1
            DistSW2 (10.255.0.4)     → 10.255.0.1
            DistSW3 (10.255.0.5)     → 10.255.0.1
            DistSW4 (10.255.0.6)     → 10.255.0.1
            SrvSW1 (10.255.0.7)      → 10.255.0.1
            SrvSW2 (10.255.0.8)      → 10.255.0.1
     |
Stratum 5:  AccSW1-3              → 10.99.1.1 (DistSW1)
            AccSW4-6              → 10.99.2.1 (DistSW2)
            AccSW7-9              → 10.99.3.1 (DistSW3)
            AccSW10-12            → 10.99.4.1 (DistSW4)
            SW-Security-Mgmt      → 10.40.0.252 / .253
```

---

# PART 10 — DNS RECORDS

| Hostname | IP |
|----------|-----|
| app-server.utcnbogyou.local | 10.20.0.10 |
| app-bkp.utcnbogyou.local | 10.20.0.11 |
| dns.utcnbogyou.local | 10.20.0.20 |
| file-server.utcnbogyou.local | 10.21.0.10 |
| file-bkp.utcnbogyou.local | 10.21.0.11 |
| ftp.utcnbogyou.local | 10.21.0.10 |
| database.utcnbogyou.local | 10.30.0.10 |
| ids.utcnbogyou.local | 10.40.0.10 |
| tacacs.utcnbogyou.local | 10.40.0.60 |
| radius.utcnbogyou.local | 10.40.0.61 |
| coresw1.utcnbogyou.local | 10.255.0.1 |
| coresw2.utcnbogyou.local | 10.255.0.2 |
| distsw1.utcnbogyou.local | 10.255.0.3 |
| distsw2.utcnbogyou.local | 10.255.0.4 |
| distsw3.utcnbogyou.local | 10.255.0.5 |
| distsw4.utcnbogyou.local | 10.255.0.6 |
| srvsw1.utcnbogyou.local | 10.255.0.7 |
| srvsw2.utcnbogyou.local | 10.255.0.8 |

---


---

## Section G — DMZ + Edge + Branch Devices

### Cloud9 Network (10.255.99.0/24 — Internet Simulation)

| Device | Interface | IP | Purpose |
|--------|-----------|-----|---------|
| EVE-NG Host | pnet9 | 10.255.99.1 | Gateway for all Cloud9 devices |
| ISP-1 | e0/1 | 10.255.99.100 | Internet uplink |
| ISP-2 | e0/1 | 10.255.99.200 | Internet uplink |
| RouterBranchEgypt | e0/0 | 10.255.99.150 | Branch WAN |

### ISP Links (RFC 5737 addresses)

| Link | Subnet | Device A | Device B |
|------|--------|----------|----------|
| ISP-1 ↔ Edge-R1 | 203.0.113.0/30 | ISP-1 e0/0 (.1) | Edge-R1 e0/0 (.2) |
| ISP-2 ↔ Edge-R2 | 198.51.100.0/30 | ISP-2 e0/0 (.1) | Edge-R2 e0/0 (.2) |
| Edge-R1 ↔ Edge-R2 (iBGP) | 10.0.100.0/30 | Edge-R1 e0/1 (.1) | Edge-R2 e0/1 (.2) |

### Edge ↔ Firewall Links

| Link | Subnet | Device A | Device B |
|------|--------|----------|----------|
| Edge-R1 ↔ PA-VM | 10.0.101.0/30 | Edge-R1 e0/2 (.1) | PA-VM eth1/1 (.2) |
| PA-VM ↔ FTDv | 10.0.103.0/30 | PA-VM eth1/3 (.1) | FTDv G0/1 (.2) |
| FTDv ↔ CoreSW1 | 10.0.200.0/30 | FTDv G0/2 (.1) | CoreSW1 e3/x (.2) |
| FTDv ↔ CoreSW2 | 10.0.201.4/30 | FTDv G0/3 (.5) | CoreSW2 e3/x (.6) |

### DMZ Network (192.168.100.0/24)

| Device | Interface | IP | PVLAN Role |
|--------|-----------|-----|-----------|
| PA-VM | eth1/2 | 192.168.100.1 | Gateway (promiscuous via DMZ-SW-1 e0/0) |
| FTDv | G0/0 | 192.168.100.2 | Inside FW (promiscuous via DMZ-SW-1 e0/1) |
| Web Server | eth0 | 192.168.100.10 | Isolated (DMZ-SW-1 e0/2) |
| Mail Gateway | eth0 | 192.168.100.20 | Isolated (DMZ-SW-1 e0/3) |
| VPN Server | eth0 | 192.168.100.30 | Isolated (DMZ-SW-1 e1/0) |
| Honeypot | eth0 | 192.168.100.50 | Isolated (DMZ-SW-1 e1/2) |
| DMZ Log Collector | eth0 | 192.168.100.60 | Isolated (DMZ-SW-1 e1/1) |

### Management IPs (VLAN 40)

| Device | IP | Connected To |
|--------|-----|-------------|
| PA-VM | 10.40.0.70 | SW-Security-Mgmt e1/0 |
| IntFW | 10.255.0.9 | CoreSW1 e4/0 + CoreSW2 e4/0 (v21: replaces FTDv) |

### Loopbacks — Section G Devices

| Device | Loopback0 | BGP AS |
|--------|-----------|--------|
| ISP-1 | 8.8.8.1 | AS 100 |
| ISP-2 | 8.8.8.2 | AS 200 |
| Edge-R1 | 10.255.0.11 | AS 65001 |
| Edge-R2 | 10.255.0.12 | AS 65001 |
| FTDv | 10.255.0.9 | OSPF Area 0 |
| RouterBranchEgypt | 10.255.0.21 | — |

### WireGuard Tunnel (10.60.0.0/24)

| Device | Tunnel IP | Role |
|--------|-----------|------|
| VPN Server | 10.60.0.1 | WireGuard server |
| Remote User 1 | 10.60.0.10 | Client |
| Remote User 2 | 10.60.0.11 | Client |
| Branch-WG | 10.60.0.20 | Site-to-site |

### Branch Egypt LAN (172.16.0.0/24)

| Device | Interface | IP |
|--------|-----------|-----|
| RouterBranchEgypt | e0/1 | 172.16.0.1 (gateway) |
| Branch-WG | eth0 | 172.16.0.20 |
| Win (DHCP) | e0 | 172.16.0.10+ |
| Branch-SW | — | L2 only (no IP) |

### DMZ-SW-1 Port Map

| Port | Device | PVLAN Mode | Status |
|------|--------|-----------|--------|
| e0/0 | PA-VM eth1/2 | Promiscuous | Active |
| e0/1 | FTDv G0/0 | Promiscuous | Active |
| e0/2 | Web Server | Isolated host | Active |
| e0/3 | Mail Gateway | Isolated host | Active |
| e1/0 | VPN Server | Isolated host | Active |
| e1/1 | DMZ Log Collector | Isolated host | Active |
| e1/2 | Honeypot | Isolated host | Active |
| e1/3 | — | Blackhole 999 | Shutdown |
| e2/0-3 | — | Blackhole 999 | Shutdown |
| e3/0-3 | — | Blackhole 999 | Shutdown |

### Branch Egypt Port Map

| Port | Device | Status |
|------|--------|--------|
| RouterBranchEgypt e0/0 | Cloud9 (WAN) | Active |
| RouterBranchEgypt e0/1 | Branch-SW e0/0 (LAN) | Active |
| RouterBranchEgypt e0/2 | — | Shutdown (blackholed) |
| RouterBranchEgypt e0/3 | — | Shutdown (blackholed) |
| Branch-SW e0/0 | RouterBranchEgypt e0/1 | Active |
| Branch-SW e0/1 | Branch-WG eth0 | Active |
| Branch-SW e0/2 | Win e0 | Active |

### BGP Peering Summary

| Peering | Type | AS Local | AS Remote | Auth |
|---------|------|----------|-----------|------|
| ISP-1 ↔ Edge-R1 | eBGP | 100 | 65001 | MD5 |
| ISP-2 ↔ Edge-R2 | eBGP | 200 | 65001 | MD5 |
| Edge-R1 ↔ Edge-R2 | iBGP | 65001 | 65001 | MD5 |

---

## Complete HORUS Device Count

| Category | Count | Devices |
|----------|-------|---------|
| IOL L3 Switches | 8 | CoreSW1-2, DistSW1-4, SrvSW1-2 |
| IOL L2 Switches | 14 | AccSW1-12, SW-Sec-Mgmt, DMZ-SW-1 |
| IOL L3 Routers | 6 | ISP-1, ISP-2, Edge-R1, Edge-R2, RouterBranchEgypt, Branch-SW |
| PA-VM | 1 | PA-VM-HORUS (PAN-OS 11.2.5) |
| FTDv | 1 | FTDv-HORUS (FTD 6.3.0) |
| Alpine VMs | 12 | App, App-Bkp, DNS, File, File-Bkp, DB, Web, Mail, VPN, Log, Honeypot, Branch-WG |
| Ubuntu VM | 1 | IDS (NEXUS SOC) |
| Windows VM | 1 | Win (Branch PC) |
| VPCs | 36 | 3 per AccSW × 12 |
| **Total** | **80** | |

---

*HORUS (UTCNBOGYOU) — Enterprise Network — Port Map & IP Map*
*All devices: 80 total · Campus + DMZ + Edge + Branch*
*v21 Final — May 2026*
