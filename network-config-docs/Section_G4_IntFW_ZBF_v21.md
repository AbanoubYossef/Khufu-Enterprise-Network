# HORUS Project — UTCNBOGYOU Enterprise Network
> *An AI-Powered Enterprise Network Architecture with Protocol-Level Micro-Segmentation and XGBoost-Based Intrusion Detection*

---

# Section G4 — IntFW (IOS Zone-Based Firewall) + OSPF Integration + Management Plane

> **Phases 38-40 — v21 — May 25, 2026** *(config block verified against live IntFW running-config, 2026-06-29)*
> **v21 UPDATE: FTDv replaced with IOSv ZBF router (IntFW)**
> FTDv's virtual NIC could not forward transit traffic in EVE-NG (data-plane bug).
> IOSv ZBF provides equivalent stateful inspection with full CLI diagnostics.
> **2026-06-29 sync:** self zone-pairs now use a dedicated `PM-SELF-PASS` policy that passes OSPF
> (via `CM-OSPF-TRAFFIC` / `ACL-OSPF`); Gi0/0 description corrected to the direct P2P link.

---

# Phase 38 — IntFW (Internal Firewall — IOS Zone-Based Policy Firewall)

## Why IntFW Replaced FTDv

FTDv in EVE-NG had a fatal data-plane issue: it created sessions and processed transit traffic internally, but the virtual NIC did not transmit forwarded packets. FDM management limited CLI diagnostics (no packet-tracer, no capture, no enable in diagnostic-cli). The Threat/IPS license was unavailable in the lab.

IntFW (IOSv with ZBF) provides:
- Stateful packet inspection (TCP/UDP/ICMP) — same as FTDv without IPS
- Zone-based security model (OUTSIDE, INSIDE) — same concept
- Native OSPF with full CLI (no FlexConfig workarounds)
- Native Syslog, NetFlow v9, SNMPv3 to IDS
- Full debugging capability (debug ip packet, show policy-map, ACL counters)
- ~256MB RAM vs FTDv's ~5.5GB — massive EVE-NG resource savings

## 38.1 — Interfaces

| Interface | Zone | IP | Connected To | Purpose |
|-----------|------|-----|-------------|---------|
| Gi0/0 | OUTSIDE | 10.0.103.2/30 | PA-VM eth1/3 (direct P2P, 10.0.103.0/30) | PA-VM facing |
| Gi0/1 | INSIDE | 10.0.200.1/30 | CoreSW1 e4/0 | Campus link 1 |
| Gi0/2 | INSIDE | 10.0.201.5/30 | CoreSW2 e4/0 | Campus link 2 |
| Gi0/3 | — | — | — | Shutdown |
| Loopback0 | — | 10.255.0.9/32 | — | Management + OSPF RID |

## 38.2 — ZBF Security Zones

| Zone | Interfaces | Description |
|------|-----------|-------------|
| OUTSIDE | Gi0/0 | Perimeter-facing (PA-VM eth1/3, direct P2P link) |
| INSIDE | Gi0/1, Gi0/2 | Campus-facing (CoreSW1, CoreSW2) |
| self | All router IPs | Router-generated traffic (implicit) |

## 38.3 — ZBF Zone-Pairs and Policies

| Zone-Pair | Direction | Policy Map | Action |
|-----------|-----------|-----------|--------|
| ZP-IN-TO-OUT | INSIDE → OUTSIDE | PM-INSIDE-TO-OUTSIDE | Inspect TCP/UDP/ICMP |
| ZP-OUT-TO-IN | OUTSIDE → INSIDE | PM-OUTSIDE-TO-INSIDE | Inspect TCP/UDP/ICMP |
| ZP-IN-TO-IN | INSIDE → INSIDE | PM-INSIDE-TO-OUTSIDE | Inspect (inter-CoreSW) |
| ZP-SELF-TO-OUT | self → OUTSIDE | **PM-SELF-PASS** | Pass OSPF, inspect TCP/UDP/ICMP, drop rest |
| ZP-SELF-TO-IN | self → INSIDE | **PM-SELF-PASS** | Pass OSPF, inspect TCP/UDP/ICMP, drop rest |
| ZP-OUT-TO-SELF | OUTSIDE → self | **PM-SELF-PASS** | Pass OSPF, inspect TCP/UDP/ICMP, drop rest |
| ZP-IN-TO-SELF | INSIDE → self | **PM-SELF-PASS** | Pass OSPF, inspect TCP/UDP/ICMP, drop rest |

> **Why PM-SELF-PASS (v21 verified):** OSPF runs over IP protocol 89, which ZBF `inspect` cannot
> track as a stateful session. The four self zone-pairs therefore use a dedicated policy that
> **passes** OSPF (matched by `ACL-OSPF` via `CM-OSPF-TRAFFIC`) so adjacencies to PA-VM and the
> Core stay up, **inspects** ordinary TCP/UDP/ICMP to/from the router (syslog, NetFlow, SNMP, NTP,
> SSH), and **drops + logs** everything else.

Traffic flow:
- Campus → Internet/DMZ: enters INSIDE (Gi0/1 or Gi0/2), inspected, exits OUTSIDE (Gi0/0) to PA-VM
- Internet/DMZ → Campus: enters OUTSIDE (Gi0/0) from PA-VM, inspected, exits INSIDE
- Both directions: stateful — return traffic automatically allowed by inspect session
- Default action: DROP + LOG (class-default on all policy-maps)

## 38.4 — Complete IntFW Configuration

```
hostname IntFW
!
service timestamps debug datetime msec
service timestamps log datetime msec localtime
service sequence-numbers
service password-encryption
no ip http server
no ip http secure-server
ip cef
!
username UTCNBOGYOU privilege 15 secret Ci$c0@UTCN123
no ip domain-lookup
ip domain-name utcnbogyou.local
ip ssh version 2
crypto key generate rsa modulus 2048
login block-for 120 attempts 3 within 60
!
! === Loopback (Management + OSPF Router-ID) ===
interface Loopback0
 ip address 10.255.0.9 255.255.255.255
!
! === Security Zones ===
zone security OUTSIDE
 description Perimeter-facing-PA-VM
zone security INSIDE
 description Campus-facing-CoreSW
!
! === Class Maps ===
class-map type inspect match-any CM-ALL-TRAFFIC
 match protocol tcp
 match protocol udp
 match protocol icmp
class-map type inspect match-any CM-OSPF-TRAFFIC
 match access-group name ACL-OSPF
!
! === Policy Maps ===
policy-map type inspect PM-INSIDE-TO-OUTSIDE
 class type inspect CM-ALL-TRAFFIC
  inspect
 class class-default
  drop log
!
policy-map type inspect PM-OUTSIDE-TO-INSIDE
 class type inspect CM-ALL-TRAFFIC
  inspect
 class class-default
  drop log
!
! Self-zone policy: pass OSPF (proto 89, not inspectable), inspect normal traffic, drop rest
policy-map type inspect PM-SELF-PASS
 class type inspect CM-OSPF-TRAFFIC
  pass
 class type inspect CM-ALL-TRAFFIC
  inspect
 class class-default
  drop log
!
! === Zone Pairs ===
zone-pair security ZP-IN-TO-OUT source INSIDE destination OUTSIDE
 service-policy type inspect PM-INSIDE-TO-OUTSIDE
zone-pair security ZP-OUT-TO-IN source OUTSIDE destination INSIDE
 service-policy type inspect PM-OUTSIDE-TO-INSIDE
zone-pair security ZP-IN-TO-IN source INSIDE destination INSIDE
 service-policy type inspect PM-INSIDE-TO-OUTSIDE
zone-pair security ZP-SELF-TO-OUT source self destination OUTSIDE
 service-policy type inspect PM-SELF-PASS
zone-pair security ZP-SELF-TO-IN source self destination INSIDE
 service-policy type inspect PM-SELF-PASS
zone-pair security ZP-OUT-TO-SELF source OUTSIDE destination self
 service-policy type inspect PM-SELF-PASS
zone-pair security ZP-IN-TO-SELF source INSIDE destination self
 service-policy type inspect PM-SELF-PASS
!
! === Interfaces ===
interface GigabitEthernet0/0
 description PA-VM-TRUST-direct-10.0.103.0/30
 ip address 10.0.103.2 255.255.255.252
 zone-member security OUTSIDE
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 no shutdown
!
interface GigabitEthernet0/1
 description CoreSW1-INSIDE-1
 ip address 10.0.200.1 255.255.255.252
 zone-member security INSIDE
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 no shutdown
!
interface GigabitEthernet0/2
 description CoreSW2-INSIDE-2
 ip address 10.0.201.5 255.255.255.252
 zone-member security INSIDE
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 no shutdown
!
interface GigabitEthernet0/3
 no ip address
 shutdown
!
! === OSPF ===
router ospf 1
 router-id 10.255.0.9
 max-metric router-lsa on-startup 60
 max-lsa 1000 warning-only
 auto-cost reference-bandwidth 10000
 timers throttle spf 50 200 5000
 timers throttle lsa 0 200 5000
 log-adjacency-changes detail
 area 0 authentication message-digest
 passive-interface default
 no passive-interface GigabitEthernet0/0
 no passive-interface GigabitEthernet0/1
 no passive-interface GigabitEthernet0/2
 network 10.0.103.0 0.0.0.3 area 0
 network 10.0.200.0 0.0.0.3 area 0
 network 10.0.201.4 0.0.0.3 area 0
 network 10.255.0.9 0.0.0.0 area 0
 default-information originate always
!
! === Static Routes ===
ip route 0.0.0.0 0.0.0.0 10.0.103.1
ip route 10.0.0.0 255.0.0.0 10.0.200.2
ip route 10.0.0.0 255.0.0.0 10.0.201.6 2
!
! === Syslog ===
logging host 10.40.0.10
logging trap informational
logging source-interface Loopback0
logging buffered 65536 informational
!
! === NetFlow v9 ===
ip flow-export version 9
ip flow-export destination 10.40.0.10 2055
ip flow-export source Loopback0
!
interface GigabitEthernet0/0
 ip flow ingress
 ip flow egress
interface GigabitEthernet0/1
 ip flow ingress
 ip flow egress
interface GigabitEthernet0/2
 ip flow ingress
 ip flow egress
!
! === ACLs ===
ip access-list standard ACL-SNMP-ACCESS
 permit 10.40.0.10
 deny any
ip access-list extended ACL-OSPF
 permit ospf any any
!
! === SNMPv3 ===
snmp-server view VIEW-MONITOR 1.3.6.1.2.1.1 included
snmp-server view VIEW-MONITOR 1.3.6.1.2.1.2 included
snmp-server view VIEW-MONITOR 1.3.6.1.2.1.4 included
snmp-server view VIEW-MONITOR 1.3.6.1.2.1.5 included
snmp-server group SNMP-RO v3 priv read VIEW-MONITOR access ACL-SNMP-ACCESS
snmp-server user SNMP-MONITOR SNMP-RO v3 auth sha Ci$c0@UTCN123 priv aes 128 Ci$c0@UTCN123
snmp-server source-interface traps Loopback0
snmp-server enable traps
!
! === NTP ===
ntp server 10.255.0.1
ntp source Loopback0
!
! === Access Hardening ===
banner motd ^CAUTHORIZED ACCESS ONLY - HORUS IntFW^C
line con 0
 exec-timeout 0 0
 logging synchronous
line vty 0 4
 exec-timeout 5 0
 login local
 transport input ssh
end
```

## 38.5 — OSPF Consistency Checklist

| Parameter | Campus (Section B) | IntFW | Match? |
|-----------|-------------------|-------|--------|
| Reference BW | 10000 | 10000 | ✅ |
| MD5 Auth | area 0 message-digest | area 0 message-digest | ✅ |
| MD5 Key | key 1 md5 Ci$c0@UTCN123 | key 1 md5 Ci$c0@UTCN123 | ✅ |
| Passive default | Yes | Yes | ✅ |
| Network type | point-to-point | point-to-point | ✅ |
| SPF timers | 50/200/5000 | 50/200/5000 | ✅ |
| LSA timers | 0/200/5000 | 0/200/5000 | ✅ |
| Log adjacency | detail | detail | ✅ |
| Router-ID | — | 10.255.0.9 | ✅ (same as FTDv) |

## 38.6 — Default Route Flow

```
ISP-1/2 → Edge-R1/R2 (BGP default 0.0.0.0/0)
   → PA-VM (static default to Edge)
   → IntFW (static default to PA-VM 10.0.103.1)
   → OSPF default-information originate always
   → CoreSW1/CoreSW2 learn 0.0.0.0/0 as O*E2
   → DistSW1-4 learn via totally stubby default (O*IA)
   → All campus devices have internet path
```

---

# Phase 39 — OSPF Integration (IntFW to Core)

> CoreSW1/CoreSW2 interfaces and IP SLA unchanged from FTDv — same IPs.

### CoreSW1 — Interface to IntFW (e4/0)

```
interface Ethernet4/0
 description IntFW-INSIDE-1
 no switchport
 ip address 10.0.200.2 255.255.255.252
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
```

### CoreSW1 — IP SLA + Default Route

```
ip sla 2
 icmp-echo 10.0.200.1 source-interface Ethernet4/0
 frequency 5
ip sla schedule 2 life forever start-time now
track 2 ip sla 2 reachability
ip route 0.0.0.0 0.0.0.0 10.0.200.1 track 2
```

### CoreSW2 — Interface to IntFW (e4/0)

```
interface Ethernet4/0
 description IntFW-INSIDE-2
 no switchport
 ip address 10.0.201.6 255.255.255.252
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
```

### CoreSW2 — IP SLA + Default Route

```
ip sla 2
 icmp-echo 10.0.201.5 source-interface Ethernet4/0
 frequency 5
ip sla schedule 2 life forever start-time now
track 2 ip sla 2 reachability
ip route 0.0.0.0 0.0.0.0 10.0.201.5 track 2
```

---

# Phase 40 — Management Plane + DNS + Monitoring

## 40.1 — SW-Security-Mgmt Port Updates

```
interface e1/0
 description PA-VM-MGMT_10.40.0.70
 switchport access vlan 40
 switchport mode access
 no cdp enable
 spanning-tree portfast edge
 spanning-tree bpduguard enable
 no shutdown
! e1/1 — available (FTDv removed)
interface e1/1
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface e1/1
 description AVAILABLE-was-FTDv-MGMT
 switchport access vlan 999
 switchport mode access
 shutdown
 no cdp enable
!
interface e1/3
 description AVAILABLE-was-TACACS
 switchport access vlan 999
 switchport mode access
 switchport nonegotiate
 shutdown
!
interface e2/0
 description AVAILABLE-was-RADIUS
 switchport access vlan 999
 switchport mode access
 switchport nonegotiate
 shutdown
```

## 40.2 — DNS Records

```bash
# On DNS Server (10.20.0.20):
# Replace FTDv entry with IntFW:
sed -i 's|address=/firepower.utcnbogyou.local/10.40.0.71|address=/intfw.utcnbogyou.local/10.255.0.9|' /etc/dnsmasq.conf
rc-service dnsmasq restart
```

## 40.3 — Syslog

IntFW sends syslog to IDS (10.40.0.10) — configured in Phase 38.
PA-VM sends syslog to DMZ Log Collector (192.168.100.60) and IDS — configured in Phase 35.

## 40.4 — SNMP

IntFW SNMPv3 configured in Phase 38 (SNMP-MONITOR user, SHA+AES, ACL restricted to IDS).

## 40.5 — NetFlow

IntFW exports traditional NetFlow v9 to IDS (10.40.0.10:2055) — configured in Phase 38.
Campus switches use Flexible NetFlow (FNF) v9 — same collector, compatible format.

## 40.6 — Prometheus Targets Update

```yaml
# On IDS (10.40.0.10), update /etc/prometheus/prometheus.yml:
# Replace FTDv target with IntFW:
  - job_name: "firewalls"
    static_configs:
      - targets:
        - "10.40.0.70"   # PA-VM (SNMP)
        - "10.255.0.9"   # IntFW (SNMP) — was 10.40.0.71 (FTDv)
```

---

## uRPF Fix — v21

> **Root cause of DMZ↔Campus failure:** uRPF (`ip verify unicast source reachable-via any`)
> on inter-switch Port-Channel links dropped packets with DMZ source addresses
> (192.168.100.x). IOL loose-mode uRPF with only a default route as the reverse
> path does not satisfy the check — packets silently dropped.
>
> **Fix:** Removed uRPF from all inter-switch Port-Channel interfaces on all 8 L3 switches.
> uRPF remains effective on access-layer SVIs where it protects against IP spoofing
> from end hosts. Infrastructure links between L3 switches do not need uRPF —
> anti-spoofing is handled by OSPF route validation and ACLs.

### Removed from:

| Device | Interfaces |
|--------|-----------|
| CoreSW1 | Po1-7, e4/0 |
| CoreSW2 | Po1-7, e4/0 |
| SrvSW1 | Po1-3 |
| SrvSW2 | Po1-3 |
| DistSW1 | Po1-3 |
| DistSW2 | Po1-3 |
| DistSW3 | Po1-3 |
| DistSW4 | Po1-3 |

---

## PA-VM Changes — v21

| Change | Old | New |
|--------|-----|-----|
| Inside route | 10.0.0.0/8 via 192.168.100.2 eth1/2 (FTDv DMZ IP) | 10.0.0.0/8 via 10.0.103.2 eth1/3 (IntFW TRUST link) |
| Asymmetric path | Not configured | `set deviceconfig setting tcp asymmetric-path bypass` |
| Deleted rules | Allow-FTDv-Return, Allow-FTDv-Transit | Removed |
| Deleted NAT | DMZ-UTurn | Removed |

---

## DMZ-SW-1 Changes — v21

| Port | Old | New |
|------|-----|-----|
| e0/1 | FTDv OUTSIDE (VLAN 100, promiscuous) | Available — blackholed to VLAN 999 |
| e1/0 | VPN-Server (192.168.100.30, WireGuard) | Honeypot (192.168.100.50) — VPN server decommissioned, VPN now on PA-VM tunnel.1 |
| e1/2 | PA-VM eth1/3 (VLAN 200) | UNUSED — blackholed to VLAN 999 (transit is a direct PA-VM↔IntFW P2P link, not bridged via DMZ-SW-1; verified 2026-06-21: VLAN 200 MAC table empty while IntFW↔PA-VM ping 100%) |
| e1/3 | FTDv pa-link G0/1 (VLAN 200) | UNUSED — blackholed to VLAN 999 (see e1/2) |
| VLAN 200 | FW-TRANSIT (bridge PA-VM↔IntFW) | REMOVED — carries nothing; PA-VM eth1/3 ↔ IntFW Gi0/0 is a direct 10.0.103.0/30 cable |
| PVLAN | VLAN 100/101 non-operational (IOL bug) | **Operational — verified 2026-06-21**: isolated PVLAN enforced (server-to-server blocked at L2; server-to-gateway/Internet OK) |

---

## Verified Connectivity — v21

| Test | Source | Destination | Result |
|------|--------|-------------|--------|
| Web Server → DNS | 192.168.100.10 | 10.20.0.20 | ✅ 100% |
| DNS → Web Server | 10.20.0.20 | 192.168.100.10 | ✅ (via default route) |
| PA-VM → Web Server | 10.0.103.1 | 192.168.100.10 | ✅ 100% |
| PA-VM → DNS | 10.0.103.1 | 10.20.0.20 | ✅ 100% |
| CoreSW1 → Web Server | 10.255.0.1 | 192.168.100.10 | ✅ 100% |
| VPC (IT-Admin) → DNS | 10.13.1.x | 10.20.0.20 | ✅ 100% |
| Branch Egypt → DNS | 172.16.0.1 | 10.20.0.20 | ✅ 100% |
| Branch Egypt → Web Server | 172.16.0.1 | 192.168.100.10 | ✅ 100% |
| Branch Egypt → CoreSW1 | 172.16.0.1 | 10.255.0.1 | ✅ 100% |
| IntFW ↔ CoreSW1 OSPF | 10.0.200.1 | 10.0.200.2 | ✅ FULL |
| IntFW ↔ CoreSW2 OSPF | 10.0.201.5 | 10.0.201.6 | ✅ FULL |
| IPsec IKEv2 VPN | RouterBranchEgypt | PA-VM | ✅ READY |

---

## Security Zones (Complete Network — v21)

```
+-----------------------------------------------------------+
| OUTSIDE (Untrusted)                                       |
| ISP-1 (AS 100), ISP-2 (AS 200)                           |
| Edge-R1, Edge-R2 - BGP, ACL filtering                    |
+-----------------------------------------------------------+
| PERIMETER (Palo Alto PA-VM)                               |
| App-ID, SSL Decrypt, URL Filter, Threat Prevention, NAT  |
+-----------------------------------------------------------+
| DMZ (192.168.100.0/24)                                    |
| DMZ-SW-1 (VLAN 100 isolated PVLAN)                        |
| Web (.10), Mail (.20), Honeypot (.50), Log (.60)          |
+-----------------------------------------------------------+
| INTERNAL FIREWALL (IntFW — IOS ZBF)                       |
| Stateful Inspection (TCP/UDP/ICMP), OSPF to Core          |
| NetFlow v9, SNMPv3, Syslog to IDS                         |
+-----------------------------------------------------------+
| INSIDE (Campus - 10.0.0.0/8)                              |
| CoreSW1/2 > DistSW1-4 > AccSW1-12                        |
| 4 Buildings, 36 VPCs, OSPF totally stubby                 |
| HSRPv2, SNMPv3, Syslog, FNF NetFlow, RSPAN               |
+-----------------------------------------------------------+
```

---

## FTDv vs IntFW Comparison

| Feature | FTDv (removed) | IntFW (replacement) |
|---------|---------------|-------------------|
| Stateful inspection | ✅ (LINA engine) | ✅ (IOS ZBF inspect) |
| Zone-based policy | ✅ (2 zones) | ✅ (2 zones + self) |
| OSPF integration | ⚠️ FlexConfig only | ✅ Native CLI |
| IPS/Snort | ⚠️ Needs license | ❌ Not available |
| AMP/File inspection | ⚠️ Needs license | ❌ Not available |
| Syslog to IDS | ✅ Connection events | ✅ Native logging |
| NetFlow to IDS | ✅ NSEL (FlexConfig) | ✅ NetFlow v9 native |
| SNMPv3 | ⚠️ Limited in FDM | ✅ Full SNMPv3 |
| Packet debugging | ❌ No CLI access | ✅ debug ip packet, ACL counters |
| RAM usage | ~5.5 GB | ~256 MB |
| Transit forwarding | ❌ EVE-NG data-plane bug | ✅ Works |

> **Net assessment:** IntFW loses IPS/AMP capability (which was unlicensed anyway).
> PA-VM retains full Threat Prevention (AV, Anti-Spyware, VP, URL, File Blocking,
> WildFire) at the perimeter. Defense-in-depth is maintained with dual-vendor
> (Palo Alto perimeter + Cisco IOS internal) and the stateful inspection boundary
> between DMZ and campus is functional.

---

*HORUS (UTCNBOGYOU) — Section G4: IntFW ZBF + OSPF + Management*
*Phases 38-40 — v21 — May 25, 2026*
