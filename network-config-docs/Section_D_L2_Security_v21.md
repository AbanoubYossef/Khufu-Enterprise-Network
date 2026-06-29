# HORUS Project — UTCNBOGYOU Enterprise Network
> *An AI-Powered Enterprise Network Architecture with Protocol-Level Micro-Segmentation and XGBoost-Based Intrusion Detection*

---

# HORUS — UTCNBOGYOU Enterprise Network — Section D: L2 Security

**Port Security · CDP/LLDP · DTP · DHCP Snooping · DAI · Base Hardening**
**All 21 Switches · Each phase contains ONLY its own commands**

> **This section covers:**
> - Phase 16 — Base Hardening (services, SSH, banners, login, errdisable)
> - Phase 17 — switchport nonegotiate (DTP disable)
> - Phase 18 — Port Security (AccSW1–12)
> - Phase 19 — CDP/LLDP Hardening
> - Phase 20 — DHCP Snooping (AccSW1–12)
> - Phase 21 — Dynamic ARP Inspection (DistSW1–4, SrvSW1/2)

> **v21 CHANGES (May 2026):**
> - SW-Security-Mgmt e1/1 (was FTDv-MGMT): Blackholed → VLAN 999, shutdown
> - SW-Security-Mgmt e1/3 (was TACACS 10.40.0.60): Blackholed → VLAN 999, shutdown
> - SW-Security-Mgmt e2/0 (was RADIUS 10.40.0.61): Blackholed → VLAN 999, shutdown
> - SW-Security-Mgmt e1/0 (PA-VM-MGMT 10.40.0.70): Added `no cdp enable`, portfast, bpduguard
> - VMAP-VLAN40 on SrvSW1/SrvSW2: Removed TACACS/RADIUS sequences (seq 50/60)
> - Stale ACLs removed: MATCH-ALLOWED-TO-SEC (old loopback IPs), COUNT-DMZ-OUT (debug)
> - Base hardening (Phase 16) applied to CoreSW1, CoreSW2, DistSW1, DistSW2, SW-Security-Mgmt
> - DistSW1/DistSW2: Added `switchport nonegotiate` on all trunk ports (Phase 17 retroactive)
> - DistSW1 hostname fixed: DisrSW1 → DistSW1


---

# Phase 16 — Base Hardening

> **This phase ONLY:** Global services, SSH, username, banner, console/VTY lines, errdisable recovery.
> Applied to **all 21 switches**.

### All 21 Switches

```
conf t
service timestamps debug datetime msec
service timestamps log datetime msec localtime
service sequence-numbers
service password-encryption
service compress-config
no ip http server
no ip http secure-server
ip cef
no ipv6 cef

errdisable recovery cause bpduguard
errdisable recovery cause security-violation
errdisable recovery interval 300

username UTCNBOGYOU privilege 15 secret Ci$c0@UTCN123

ip ssh version 2
ip ssh server algorithm encryption aes128-ctr aes192-ctr aes256-ctr
ip ssh client algorithm encryption aes128-ctr aes192-ctr aes256-ctr

login block-for 120 attempts 3 within 60

line con 0
 exec-timeout 0 0
 logging synchronous

line vty 0 4
 exec-timeout 5 0
 login local
 transport input ssh

banner motd ^C
  AUTHORIZED ACCESS ONLY
  UTCNBOGYOU LAB
  Unauthorized access is prohibited and monitored.
^C
end
```

### Verification

```
show ip ssh
! SSH version 2

show users
show login
```

---

# Phase 17 — DTP Disable (switchport nonegotiate)

> **This phase ONLY:** `switchport nonegotiate` on every trunk and access port.
> Prevents DTP negotiation attacks.

---

### DistSW1

```
conf t
! Trunk ports
interface e1/0
 switchport nonegotiate
interface e1/1
 switchport nonegotiate
interface e1/2
 switchport nonegotiate
interface e2/0
 switchport nonegotiate
interface e2/1
 switchport nonegotiate
interface e2/2
 switchport nonegotiate
end
```

### DistSW2

```
conf t
interface e1/0
 switchport nonegotiate
interface e1/1
 switchport nonegotiate
interface e1/2
 switchport nonegotiate
interface e2/0
 switchport nonegotiate
interface e2/1
 switchport nonegotiate
interface e2/2
 switchport nonegotiate
end
```

### DistSW3

```
conf t
interface e1/0
 switchport nonegotiate
interface e1/1
 switchport nonegotiate
interface e1/2
 switchport nonegotiate
interface e2/0
 switchport nonegotiate
interface e2/1
 switchport nonegotiate
interface e2/2
 switchport nonegotiate
end
```

### DistSW4

```
conf t
interface e1/0
 switchport nonegotiate
interface e1/1
 switchport nonegotiate
interface e1/2
 switchport nonegotiate
interface e1/3
 switchport nonegotiate
interface e2/0
 switchport nonegotiate
interface e2/1
 switchport nonegotiate
end
```

### SrvSW1

```
conf t
! Server access ports
interface e2/0
 switchport nonegotiate
interface e2/1
 switchport nonegotiate
interface e2/2
 switchport nonegotiate
! Trunk to SW-Security-Mgmt
interface e2/3
 switchport nonegotiate
end
```

### SrvSW2

```
conf t
interface e2/0
 switchport nonegotiate
interface e2/1
 switchport nonegotiate
interface e2/2
 switchport nonegotiate
interface e2/3
 switchport nonegotiate
end
```

### SW-Security-Mgmt

```
conf t
! Trunks
interface e0/0
 switchport nonegotiate
interface e0/1
 switchport nonegotiate
! Access ports
interface e0/2
 switchport nonegotiate
interface e0/3
 switchport nonegotiate
interface e1/3
 switchport nonegotiate
interface e2/0
 switchport nonegotiate
end
```

### AccSW1 through AccSW12 (all identical)

```
conf t
! Trunks
interface e0/0
 switchport nonegotiate
interface e0/1
 switchport nonegotiate
! VPC access ports
interface e0/2
 switchport nonegotiate
interface e0/3
 switchport nonegotiate
interface e1/0
 switchport nonegotiate
end
```

### Verification

```
show interfaces e0/0 switchport | include Negotiation
! Negotiation of Trunking: Off
```

---

# Phase 18 — Port Security

> **This phase ONLY:** `switchport port-security` on end-device access ports.
> Applied to **AccSW1–12** VPC ports only (e0/2, e0/3, e1/0).

### AccSW1 through AccSW12 (all identical)

```
conf t
interface range e0/2-3
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security aging time 30
 switchport port-security aging type inactivity

interface e1/0
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security aging time 30
 switchport port-security aging type inactivity
end
```

### Verification

```
show port-security
show port-security interface e0/2
show port-security address
```

---

# Phase 19 — CDP/LLDP Hardening

> **This phase ONLY:** Disable CDP and LLDP on all end-device ports and blackhole ports.
> Keep CDP/LLDP enabled on trunk/uplink ports for network discovery.

---

### DistSW1, DistSW2, DistSW3, DistSW4

> No end-device ports — all ports are trunks or L3 uplinks. Blackhole ports only.

```
conf t
interface range e3/0-3
 no cdp enable
 no lldp transmit
 no lldp receive
end
```

### SrvSW1

> Server access ports + blackhole ports.

```
conf t
! Server ports
interface range e2/0-2
 no cdp enable
 no lldp transmit
 no lldp receive

! Blackhole ports
interface range e1/2-3, e3/0-3
 no cdp enable
 no lldp transmit
 no lldp receive
end
```

### SrvSW2

```
conf t
! Server ports
interface e2/0
 no cdp enable
 no lldp transmit
 no lldp receive
interface e2/1
 no cdp enable
 no lldp transmit
 no lldp receive
interface e2/3
 no cdp enable
 no lldp transmit
 no lldp receive

! Blackhole ports
interface range e1/2-3, e3/0-3
 no cdp enable
 no lldp transmit
 no lldp receive
end
```

### SW-Security-Mgmt

> End-device ports (IDS, TACACS, RADIUS) + blackhole ports.

```
conf t
! End-device ports
interface e0/2
 no cdp enable
 no lldp transmit
 no lldp receive
interface e1/3
 no cdp enable
 no lldp transmit
 no lldp receive
interface e2/0
 no cdp enable
 no lldp transmit
 no lldp receive

! Blackhole ports
interface range e1/0-2, e2/1-3, e3/0-3
 no cdp enable
 no lldp transmit
 no lldp receive
end
```

### AccSW1 through AccSW12 (all identical)

> VPC access ports + blackhole ports.

```
conf t
! VPC ports
interface range e0/2-3
 no cdp enable
 no lldp transmit
 no lldp receive
interface e1/0
 no cdp enable
 no lldp transmit
 no lldp receive

! Blackhole ports
interface range e1/1-3, e2/0-3, e3/0-3
 no cdp enable
 no lldp transmit
 no lldp receive
end
```

### Verification

```
show cdp interface
! Only trunk/uplink ports should show CDP enabled

show lldp interface
! Same — only trunks/uplinks
```

---

# Phase 20 — DHCP Snooping

> **This phase ONLY:** DHCP snooping global enable, per-VLAN enable, trust on uplink ports.
> Applied to **AccSW1–12** only.
> Distribution switches do NOT run DHCP snooping (breaks relay agent).

---

### AccSW1, AccSW2, AccSW3 — Building 1

```
conf t
ip dhcp snooping
ip dhcp snooping vlan 110-113,150-152
no ip dhcp snooping information option

interface e0/0
 ip dhcp snooping trust
interface e0/1
 ip dhcp snooping trust
end
```

### AccSW4, AccSW5, AccSW6 — Building 2

```
conf t
ip dhcp snooping
ip dhcp snooping vlan 210-213,250-252
no ip dhcp snooping information option

interface e0/0
 ip dhcp snooping trust
interface e0/1
 ip dhcp snooping trust
end
```

### AccSW7, AccSW8, AccSW9 — Building 3

```
conf t
ip dhcp snooping
ip dhcp snooping vlan 310-313,350-352
no ip dhcp snooping information option

interface e0/0
 ip dhcp snooping trust
interface e0/1
 ip dhcp snooping trust
end
```

### AccSW10, AccSW11, AccSW12 — Building 4

```
conf t
ip dhcp snooping
ip dhcp snooping vlan 410-413,450-452
no ip dhcp snooping information option

interface e0/0
 ip dhcp snooping trust
interface e0/1
 ip dhcp snooping trust
end
```

> **No IPSG** (`ip verify source`) — incompatible with dual DHCP + cross-connected topology. IPSG binding table goes stale when backup DHCP serves clients via the secondary uplink.

### Verification

```
show ip dhcp snooping
show ip dhcp snooping binding
```

---

# Phase 21 — Dynamic ARP Inspection (DAI)

> **This phase ONLY:** DAI global enable per VLAN, validation, trust on uplink/server ports.
> Applied to **DistSW1–4** and **SrvSW1/2**.
> Access switches do NOT run DAI (handled at distribution layer).

---

### DistSW1, DistSW2

```
conf t
ip arp inspection vlan 110-113,150-152,199,210-213,250-252,299
ip arp inspection validate src-mac dst-mac ip

! Trust uplink trunks to access switches (both primary and cross-connect)
interface e1/0
 ip arp inspection trust
interface e1/1
 ip arp inspection trust
interface e1/2
 ip arp inspection trust
interface e2/0
 ip arp inspection trust
interface e2/1
 ip arp inspection trust
interface e2/2
 ip arp inspection trust
end
```

### DistSW3, DistSW4

```
conf t
ip arp inspection vlan 310-313,350-352,399,410-413,450-452,499
ip arp inspection validate src-mac dst-mac ip

interface e1/0
 ip arp inspection trust
interface e1/1
 ip arp inspection trust
interface e1/2
 ip arp inspection trust
```

#### DistSW3 additional (B3 primary e2/0-2)

```
interface e2/0
 ip arp inspection trust
interface e2/1
 ip arp inspection trust
interface e2/2
 ip arp inspection trust
end
```

#### DistSW4 additional (B4 primary e1/3, e2/0-1)

```
interface e1/3
 ip arp inspection trust
interface e2/0
 ip arp inspection trust
interface e2/1
 ip arp inspection trust
end
```

### SrvSW1

```
conf t
ip arp inspection vlan 20-21,30,40
ip arp inspection validate src-mac dst-mac ip

! Trust server access ports (static IPs)
interface e2/0
 ip arp inspection trust
interface e2/1
 ip arp inspection trust
interface e2/2
 ip arp inspection trust
! Trust trunk to SW-Security-Mgmt
interface e2/3
 ip arp inspection trust
end
```

### SrvSW2

```
conf t
ip arp inspection vlan 20-21,30,40
ip arp inspection validate src-mac dst-mac ip

interface e2/0
 ip arp inspection trust
interface e2/1
 ip arp inspection trust
interface e2/2
 ip arp inspection trust
interface e2/3
 ip arp inspection trust
end
```

### Verification

```
show ip arp inspection
show ip arp inspection vlan 110
show ip arp inspection interfaces
show ip arp inspection statistics
```

---

## Phase Summary — What goes where

| Command | Phase | Applied To |
|---------|-------|------------|
| `service timestamps`, `ip ssh`, `banner`, `login block-for` | Phase 16 Base Hardening | All 21 switches |
| `switchport nonegotiate` | Phase 17 DTP Disable | All trunk + access switchports |
| `switchport port-security` | Phase 18 Port Security | AccSW1–12 VPC ports |
| `no cdp enable`, `no lldp` | Phase 19 CDP/LLDP | End-device + blackhole ports |
| `ip dhcp snooping`, `ip dhcp snooping trust` | Phase 20 DHCP Snooping | AccSW1–12 |
| `ip arp inspection`, `ip arp inspection trust` | Phase 21 DAI | DistSW1–4, SrvSW1/2 |

---

*HORUS — UTCNBOGYOU Enterprise Network — Section D: L2 Security*
*Phases 16–21 · Each phase contains ONLY its own commands*
*v21 Final — May 2026*
---

# Phase 22 — DHCP Snooping Rate-Limit

> **This phase ONLY:** `ip dhcp snooping limit rate` on untrusted access ports + errdisable recovery.
> Blocks DHCP starvation floods (dhcpig/yersinia). Requires DHCP snooping enabled (Phase 20).

---

### AccSW1 through AccSW12 (all identical)

```
conf t
interface range e0/2-3
 ip dhcp snooping limit rate 15
interface e1/0
 ip dhcp snooping limit rate 15

errdisable recovery cause dhcp-rate-limit
errdisable recovery interval 300
end
```

### Verification

```
show ip dhcp snooping | include rate
! Should show rate limit 15 on access ports

show errdisable recovery
! Should show dhcp-rate-limit with 300 sec interval
```

---

# Phase 23 — SNMP Disable on L2 Switches

> **This phase ONLY:** Remove all SNMP communities and disable SNMP agent on L2 switches.
> L3 switches keep SNMPv3 (Phase 29 in Section F). L2 switches have no need for SNMP.
>
> **Applied to:** AccSW1–12, SW-Security-Mgmt (13 L2 switches).

---

### AccSW1 through AccSW12 + SW-Security-Mgmt

```
conf t
no snmp-server community public
no snmp-server community private
no snmp-server
end
```

### Verification

```
show snmp community
! Should return nothing

show snmp
! Should show: SNMP agent not enabled
```

---

# Phase 24 — WPAD/ISATAP DNS Sinkhole

> **This phase ONLY:** Block WPAD and ISATAP proxy auto-discovery attacks via DNS sinkhole.
> Applied to DNS server (Alpine dnsmasq on 10.20.0.20), not on switches.

---

### DNS Server — 10.20.0.20

```bash
cat >> /etc/dnsmasq.conf << 'EOF'

# === WPAD + ISATAP Proxy Attack Prevention ===
address=/wpad.utcnbogyou.local/127.0.0.1
address=/wpad/127.0.0.1
address=/proxy.utcnbogyou.local/127.0.0.1
address=/isatap.utcnbogyou.local/127.0.0.1
address=/isatap/127.0.0.1
EOF

rc-service dnsmasq restart
```

### Verification

```bash
nslookup wpad.utcnbogyou.local 127.0.0.1
# Should return: 127.0.0.1

nslookup isatap.utcnbogyou.local 127.0.0.1
# Should return: 127.0.0.1
```

---

## Updated Phase Summary — Section D

| Command | Phase | Applied To |
|---------|-------|------------|
| `service timestamps`, `ip ssh`, `banner`, `login block-for` | Phase 16 Base Hardening | All 21 switches |
| `switchport nonegotiate` | Phase 17 DTP Disable | All trunk + access switchports |
| `switchport port-security` | Phase 18 Port Security | AccSW1–12 VPC ports |
| `no cdp enable`, `no lldp` | Phase 19 CDP/LLDP | End-device + blackhole ports |
| `ip dhcp snooping`, `ip dhcp snooping trust` | Phase 20 DHCP Snooping | AccSW1–12 |
| `ip arp inspection`, `ip arp inspection trust` | Phase 21 DAI | DistSW1–4, SrvSW1/2 |
| `ip dhcp snooping limit rate 15` | Phase 22 DHCP Rate-Limit | AccSW1–12 access ports |
| `no snmp-server` | Phase 23 SNMP Disable (L2) | AccSW1–12, SW-Sec-Mgmt |
| WPAD/ISATAP DNS sinkhole | Phase 24 WPAD Block | DNS Server (10.20.0.20) |

---

*HORUS — UTCNBOGYOU Enterprise Network — Section D: L2 Security*
*Phases 16–24 · Each phase contains ONLY its own commands*
*v21 Final — May 2026*
