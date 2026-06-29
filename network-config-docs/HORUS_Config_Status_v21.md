# HORUS Project — Configuration Status v21
> **Last Updated: June 29, 2026**
> **v21: FTDv replaced by IntFW (IOSv ZBF), TACACS/RADIUS removed, all audit fixes applied**
> **v21+ (2026-06-29):** DMZ private-VLAN isolation now **operational & verified**; branch + remote-access VPN is **IPsec/IKEv2** on the PA-VM (WireGuard retired); **IDS + Kali route to the internet through the campus network** (out-of-band cloud NIC removed — Kali on IT-Admin VLAN 113 for detection testing); duplicate/superseded config docs removed.

---

## v21 Changes from v19

| Change | Details |
|--------|---------|
| FTDv → IntFW | Replaced FTDv with IOSv Zone-Based Firewall due to EVE-NG data-plane bug |
| TACACS/RADIUS removed | Servers deleted, DNS records removed, SW-Security-Mgmt ports blackholed |
| Base hardening | Applied to CoreSW1, CoreSW2, DistSW1, DistSW2, SW-Security-Mgmt |
| DistSW1 hostname | Fixed DisrSW1 → DistSW1 |
| Default routes | Duplicate untracked defaults removed on CoreSW1/CoreSW2 (tracked only) |
| RSPAN | Updated SrvSW1/SrvSW2 sources to include server access ports + Po2/Po3 |
| SW-Security-Mgmt session 2 | Added mirrors for IDS (e0/2) + PA-VM (e1/0) management ports |
| Stale ACLs | Removed COUNT-DMZ-OUT, MATCH-ALLOWED-TO-SEC |
| IntFW OSPF | Added max-metric router-lsa on-startup 60, max-lsa 1000 warning-only |
| DistSW1/DistSW2 | Added switchport nonegotiate on trunk ports, ip flow-cache timeout active 1 |
| SrvSW1 | Removed empty Po4-Po7 |

---

## ✅ COMPLETED — All Devices

### IntFW (Internal Firewall — IOSv ZBF) — Replaces FTDv
- 3 interfaces: GigE0/0 (OUTSIDE to PA-VM), GigE0/1 (INSIDE to CoreSW1), GigE0/2 (INSIDE to CoreSW2)
- Zone-Based Policy Firewall: OUTSIDE + INSIDE zones
- ZBF policies: inspect TCP/UDP/ICMP, pass OSPF, drop all else
- OSPF area 0 with MD5, max-metric on-startup 60, max-lsa 1000
- Static routes: default via PA-VM, campus via CoreSW1/CoreSW2
- NetFlow v9 to IDS (10.40.0.10:2055)
- Syslog to IDS (10.40.0.10)
- SNMPv3 (SNMP-RO user, VIEW-MONITOR)
- `default-information originate always` propagates internet default to campus

### PA-VM (Perimeter Firewall) — https://10.40.0.70
- 5 zones: UNTRUST, DMZ, TRUST, VPN, MGMT
- 5 interfaces: eth1/1-1/4 + tunnel.1
- 14 granular security rules
- 5 NAT rules (incl VPN exclusion)
- Threat Prevention: AV, Anti-Spyware, VP strict, URL, File Blocking, WildFire
- Zone Protection: UNTRUST-PROTECT, DMZ-PROTECT
- DoS Protection: WEB-DOS-PROTECT
- Custom App-ID: NEXUS-API (tcp/8000), GRAFANA-DASHBOARD (tcp/3000)
- Log Forwarding: FORWARD-TO-IDS → 10.40.0.10:514
- IPsec IKEv2 VPN to Branch Egypt
- Syslog to DMZ Log Collector + SNMPv3

### ISP-1, ISP-2
- Cloud9 + BGP working
- NAT for internal traffic to internet

### Edge-R1, Edge-R2
- eBGP to ISPs + iBGP between edges
- Anti-spoofing ACLs, CoPP, FNF NetFlow
- uRPF removed on Edge-R1 (anti-spoofing ACL sufficient)

### DMZ-SW-1
- Private VLAN: primary 100 (DMZ-Primary) + isolated 101 — **isolation OPERATIONAL & verified (2026-06-21)**: server ports are PVLAN-isolated hosts, firewall uplink is promiscuous (web↔mail blocked, web→gateway egresses)
- Firewall uplink + 4 DMZ servers (Web/Mail/Honeypot/Log) + blackhole

### DMZ Servers
| Server | IP | Services | Status |
|--------|-----|----------|--------|
| Web Server | 192.168.100.10 | NGINX + SSL + security headers + Fail2Ban | ✅ Running |
| Mail Gateway | 192.168.100.20 | Postfix + ClamAV + Fail2Ban | ✅ Running |
| Honeypot | 192.168.100.50 | Python honeypot (7 ports) + syslog | ✅ Running |
| DMZ Log Collector | 192.168.100.60 | rsyslog (UDP/TCP 514) | ✅ Running |

### Campus Switches — All Hardened
| Device | Base Hardening | RSPAN | OSPF | HSRP | NetFlow | CoPP |
|--------|---------------|-------|------|------|---------|------|
| CoreSW1 | ✅ v21 | — | ✅ | — | ✅ | ✅ |
| CoreSW2 | ✅ v21 | — | ✅ | — | ✅ | ✅ |
| DistSW1 | ✅ v21 | — | ✅ | ✅ | ✅ | ✅ |
| DistSW2 | ✅ v21 | — | ✅ | ✅ | ✅ | ✅ |
| DistSW3 | ✅ | — | ✅ | ✅ | ✅ | ✅ |
| DistSW4 | ✅ | — | ✅ | ✅ | ✅ | ✅ |
| SrvSW1 | ✅ | ✅ Session 1 | ✅ | ✅ | ✅ | ✅ |
| SrvSW2 | ✅ | ✅ Session 1 | ✅ | ✅ | ✅ | ✅ |
| SW-Security-Mgmt | ✅ v21 | ✅ Session 1+2 | — | — | — | — |

### SW-Security-Mgmt Port Map (v21)
| Port | Status | Description |
|------|--------|-------------|
| e0/0 | Active | Trunk PRIMARY to SrvSW1 |
| e0/1 | Active | Trunk SECONDARY to SrvSW2 |
| e0/2 | Active | IDS management (10.40.0.10) — RSPAN Session 2 source |
| e0/3 | Active | RSPAN destination to IDS ens4 |
| e1/0 | Active | PA-VM management (10.40.0.70) — RSPAN Session 2 source |
| e1/1 | Blackhole | was FTDv-MGMT (v21: removed) |
| e1/2 | Blackhole | unused |
| e1/3 | Blackhole | was TACACS (v21: removed) |
| e2/0 | Blackhole | was RADIUS (v21: removed) |
| e2/1-3 | Blackhole | unused |
| e3/0-3 | Blackhole | unused |

### CoreSW1/CoreSW2 (v21 Updates)
- Default routes: tracked only (`ip route 0.0.0.0 0.0.0.0 X.X.X.X track 2`)
- Duplicate untracked defaults removed
- L3 interfaces to IntFW (e4/0): 10.0.200.2/30 and 10.0.201.6/30
- IP SLA 2 tracks IntFW reachability

### RouterBranchEgypt
- IPsec IKEv2 tunnel to PA-VM via ISP-2/Edge-R2
- Tunnel0: 10.60.0.20 → 10.60.0.1
- DHCP for branch LAN

### DNS Server (10.20.0.20)
- All DMZ + firewall + edge DNS records
- TACACS/RADIUS DNS records removed (v21)
- IntFW record: intfw.utcnbogyou.local → 10.255.0.9

### DHCP Servers
| Server | IP | Role | Ranges |
|--------|-----|------|--------|
| App-Server | 10.20.0.10 | Primary | .20-.110 per VLAN |
| App-Server-Bkp | 10.20.0.11 | Secondary | .111-.200 per VLAN |

> **⚠️ CRITICAL:** After any EVE-NG restart, run `rc-service dnsmasq restart` on BOTH DHCP servers. dnsmasq enters stale state after VM reboot.

---

## ⚠️ Remaining Items

| Item | Notes |
|------|-------|
| Prometheus DMZ targets | Add on IDS VM when available |
| Grafana DMZ dashboard | Create on IDS VM |
| SrvSW1 static /32 routes | 10 host routes to SrvSW2 — verify intent |
| Phase numbering | Per-section collisions in source docs (D22-24 vs E22-24, F28 vs E28, F33 vs G33); the thesis renumbers globally 1–44 |

> **Resolved since v21:** DMZ-SW-1 PVLAN isolation is now operational (was "not functional"); device count is **80** (the stale Section G4/FTDv doc that said 76 has been removed).

---

## Key Access Info

| Device | URL | Credentials |
|--------|-----|-------------|
| PA-VM | https://10.40.0.70 | admin / Ci$c0@UTCN123 |
| IntFW | console (IOSv) | UTCNBOGYOU / Ci$c0@UTCN123 |
| IDS Grafana | http://10.40.0.10:3000 | — |
| IPsec PSK | — | Ci$c0@UTCN123 |

---

*HORUS (UTCNBOGYOU) — Configuration Status*
*v21 Final — May 2026*
