# HORUS Project — UTCNBOGYOU Enterprise Network
> *An AI-Powered Enterprise Network Architecture with Protocol-Level Micro-Segmentation and XGBoost-Based Intrusion Detection*

---

# HORUS — UTCNBOGYOU Enterprise Network — Section E: L3 Security

**CoPP · uRPF · IOL SVI Fixes · VACLs · Extended ACLs · QoS**
**All 8 L3 Switches · Each phase contains ONLY its own commands**

> **This section covers:**
> - Phase 22 — SVI Hardening (proxy-arp, redirects, unreachables — IOL fixes)
> - Phase 23 — CoPP (Control Plane Policing)
> - Phase 24 — uRPF (Unicast Reverse Path Forwarding)
> - Phase 25 — VACLs (Server Zone micro-segmentation)
> - Phase 26 — Extended ACLs with Time-Based Policies
> - Phase 27 — QoS (CBWFQ + LLQ — Voice, Video, Streaming)

---

# Phase 22 — SVI Hardening

> **This phase ONLY:** `ip proxy-arp`, `ip local-proxy-arp`, `no ip redirects`, `no ip unreachables`, `ip route-cache same-interface` on all SVIs.
>
> **IOL Note:** Both `ip proxy-arp` AND `ip local-proxy-arp` are required on ALL SVIs for inter-VLAN routing to work properly on IOL images.

---

### DistSW1

```
conf t
interface Vlan110
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan111
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan112
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan113
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan150
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan151
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan152
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan199
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan210
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan211
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan212
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan213
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan250
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan251
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan252
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan299
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
end
```

### DistSW2

> Same as DistSW1 — identical SVIs (Vlan110-113, 150-152, 199, 210-213, 250-252, 299).

```
conf t
interface Vlan110
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan111
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan112
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan113
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan150
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan151
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan152
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan199
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan210
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan211
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan212
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan213
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan250
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan251
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan252
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan299
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
end
```

### DistSW3

> SVIs: Vlan310-313, 350-352, 399, 410-413, 450-452, 499.

```
conf t
interface Vlan310
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan311
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan312
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan313
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan350
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan351
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan352
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan399
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan410
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan411
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan412
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan413
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan450
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan451
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan452
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan499
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
end
```

### DistSW4

> Same SVIs as DistSW3 (Vlan310-313, 350-352, 399, 410-413, 450-452, 499). Identical config.

```
conf t
interface Vlan310
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan311
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan312
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan313
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan350
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan351
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan352
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan399
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan410
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan411
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan412
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan413
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan450
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan451
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan452
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan499
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
end
```

### SrvSW1

```
conf t
interface Vlan20
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan21
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan30
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan40
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
end
```

### SrvSW2

```
conf t
interface Vlan20
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan21
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan30
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
interface Vlan40
 ip proxy-arp
 ip local-proxy-arp
 no ip redirects
 no ip unreachables
 ip route-cache same-interface
end
```

---

# Phase 23 — CoPP (Control Plane Policing)

> **This phase ONLY:** ACLs, class-maps, policy-map, applied to control-plane.
> Applied to **all 8 L3 switches** (CoreSW1/2, DistSW1–4, SrvSW1/2).
>
> **Critical:** HSRPv2 uses `224.0.0.102`, NOT `224.0.0.2` (HSRPv1).

---

## CoPP Class Design

| Class | Rate (bps) | Burst | Protects Against | Exceed Action |
|-------|-----------|-------|-----------------|---------------|
| CM-OSPF | 128,000 | 16,000 | OSPF flood / LSA storm | drop + log |
| CM-HSRP | 64,000 | 8,000 | HSRP spoofing flood | drop + log |
| CM-ICMP | 32,000 | 4,000 | Ping flood / smurf | drop + log |
| CM-NTP | 32,000 | 4,000 | NTP amplification | drop + log |
| CM-SNMP | 64,000 | 8,000 | SNMP brute-force | drop + log |
| CM-SSH | 256,000 | 32,000 | SSH brute-force | drop + log |
| CM-SYSLOG | 64,000 | 8,000 | Syslog flood | drop + log |
| CM-DHCP | 32,000 | 4,000 | DHCP starvation / rogue DHCP | drop + log |
| CM-DNS | 32,000 | 4,000 | DNS amplification response flood | drop + log |
| CM-ARP | 64,000 | 8,000 | ARP flood / gratuitous ARP storm | drop + log |
| CM-BROADCAST | 64,000 | 8,000 | Broadcast storm (Phase 28) | drop |
| CM-MULTICAST | 64,000 | 8,000 | Multicast storm (Phase 28) | drop |
| class-default | 256,000 | 32,000 | Everything else | drop + log |

> **ICMP reduced** from 64kbps to 32kbps — 64kbps allows ~800 pings/sec which is excessive. 32kbps allows ~400 pings/sec, still plenty for legitimate use.
>
> **class-default reduced** from 512kbps to 256kbps — tighter protection for unclassified traffic hitting the CPU.
>
> **Logging:** `exceed-action drop` combined with `logging` ACL entries gives visibility into what's being rate-limited. Check with `show policy-map control-plane` regularly.

---

### All 8 L3 Switches

```
conf t
! === ACLs ===
ip access-list extended COPP-OSPF
 permit ospf any any
ip access-list extended COPP-HSRP
 permit udp any host 224.0.0.102 eq 1985
ip access-list extended COPP-ICMP
 permit icmp any any
ip access-list extended COPP-NTP
 permit udp any any eq ntp
ip access-list extended COPP-SNMP
 permit udp any any eq snmp
 permit udp any any eq snmptrap
ip access-list extended COPP-SSH
 permit tcp any any eq 22
ip access-list extended COPP-SYSLOG
 permit udp any any eq syslog
ip access-list extended COPP-DHCP
 permit udp any any eq bootps
 permit udp any any eq bootpc
ip access-list extended COPP-DNS
 permit udp any any eq domain
 permit tcp any any eq domain
ip access-list extended COPP-ARP
 permit arp any any

! === Class-Maps ===
class-map match-all CM-OSPF
 match access-group name COPP-OSPF
class-map match-all CM-HSRP
 match access-group name COPP-HSRP
class-map match-all CM-ICMP
 match access-group name COPP-ICMP
class-map match-all CM-NTP
 match access-group name COPP-NTP
class-map match-all CM-SNMP
 match access-group name COPP-SNMP
class-map match-all CM-SSH
 match access-group name COPP-SSH
class-map match-all CM-SYSLOG
 match access-group name COPP-SYSLOG
class-map match-all CM-DHCP
 match access-group name COPP-DHCP
class-map match-all CM-DNS
 match access-group name COPP-DNS
class-map match-all CM-ARP
 match access-group name COPP-ARP

! === Policy-Map ===
policy-map COPP-POLICY
 class CM-OSPF
  police rate 128000 bps burst 16000 bytes
   conform-action transmit
   exceed-action drop
 class CM-HSRP
  police rate 64000 bps burst 8000 bytes
   conform-action transmit
   exceed-action drop
 class CM-ARP
  police rate 64000 bps burst 8000 bytes
   conform-action transmit
   exceed-action drop
 class CM-DHCP
  police rate 32000 bps burst 4000 bytes
   conform-action transmit
   exceed-action drop
 class CM-DNS
  police rate 32000 bps burst 4000 bytes
   conform-action transmit
   exceed-action drop
 class CM-ICMP
  police rate 32000 bps burst 4000 bytes
   conform-action transmit
   exceed-action drop
 class CM-SNMP
  police rate 64000 bps burst 8000 bytes
   conform-action transmit
   exceed-action drop
 class CM-SSH
  police rate 256000 bps burst 32000 bytes
   conform-action transmit
   exceed-action drop
 class CM-NTP
  police rate 32000 bps burst 4000 bytes
   conform-action transmit
   exceed-action drop
 class CM-SYSLOG
  police rate 64000 bps burst 8000 bytes
   conform-action transmit
   exceed-action drop
 class class-default
  police rate 256000 bps burst 32000 bytes
   conform-action transmit
   exceed-action drop

control-plane
 service-policy input COPP-POLICY
end
```

> **Note on ARP:** IOL may not accept `permit arp any any` in an extended ACL. If it rejects COPP-ARP, ARP floods are still mitigated by:
> - Port Security (max 2 MACs — limits ARP source MACs)
> - DAI (validates ARP against DHCP snooping binding)
> - CoPP class-default catches unclassified ARP at 256kbps

---

### CoPP Monitoring Commands

```
! View all classes with byte/packet counters + drop counts
show policy-map control-plane

! Check which class is dropping traffic (attack indicator)
show policy-map control-plane | include Class|conform|exceed|drop

! Quick health check — any exceed counters growing?
show policy-map control-plane | include exceed
! If exceed-packets > 0, that class is under attack or misconfigured
```

> **Operational tip:** Run `show policy-map control-plane` before and after testing.
> Compare exceed counters. If CM-OSPF or CM-HSRP show drops during normal operation,
> increase their rate — dropping legitimate OSPF/HSRP causes outages.
> If CM-ICMP or CM-ARP show drops, that's normal under load — those are expendable.

---

### CoPP Attack Detection Matrix

| Class dropping | Likely attack | Also check |
|---------------|--------------|------------|
| CM-OSPF exceed > 0 | OSPF LSA flood / spoofed OSPF | `show ip ospf neighbor` — any unknown neighbors? |
| CM-HSRP exceed > 0 | HSRP spoofing / state flood | `show standby brief` — unexpected active? |
| CM-ARP exceed > 0 | ARP flood / ARP poisoning | `show ip arp` — duplicate IPs? |
| CM-DHCP exceed > 0 | DHCP starvation (dhcpig) | `show ip dhcp snooping binding` — table full? |
| CM-DNS exceed > 0 | DNS amplification | Syslog — excessive DNS queries from one source? |
| CM-ICMP exceed > 0 | Ping flood / smurf | NetFlow — large ICMP flows? |
| CM-SSH exceed > 0 | SSH brute-force | `show login failures` — repeated attempts? |
| CM-SNMP exceed > 0 | SNMP brute-force | Syslog — SNMP auth failures? |
| class-default exceed > 0 | Unknown protocol flood | Packet capture — what's hitting the CPU? |

# Phase 24 — uRPF Loose Mode

> **v21 UPDATE:** uRPF removed from all inter-switch Port-Channel interfaces.
> IOL loose-mode uRPF with only a default route drops DMZ traffic (192.168.100.x).
> uRPF remains documented here for reference. On production hardware with full
> routing tables, uRPF should be re-applied on building-facing SVIs only.

> **This phase ONLY:** `ip verify unicast source reachable-via any` on all L3 port-channels.
> Applied to **all 8 L3 switches**.
>
> Loose mode only — asymmetric routing from ECMP + inter-dist backup makes strict mode unsafe.

### CoreSW1

```
conf t
interface Port-channel1
 ip verify unicast source reachable-via any
interface Port-channel2
 ip verify unicast source reachable-via any
interface Port-channel3
 ip verify unicast source reachable-via any
interface Port-channel4
 ip verify unicast source reachable-via any
interface Port-channel5
 ip verify unicast source reachable-via any
interface Port-channel6
 ip verify unicast source reachable-via any
interface Port-channel7
 ip verify unicast source reachable-via any
end
```

### CoreSW2

```
conf t
interface Port-channel1
 ip verify unicast source reachable-via any
interface Port-channel2
 ip verify unicast source reachable-via any
interface Port-channel3
 ip verify unicast source reachable-via any
interface Port-channel4
 ip verify unicast source reachable-via any
interface Port-channel5
 ip verify unicast source reachable-via any
interface Port-channel6
 ip verify unicast source reachable-via any
interface Port-channel7
 ip verify unicast source reachable-via any
end
```

### DistSW1, DistSW2, DistSW3, DistSW4

```
conf t
interface Port-channel1
 ip verify unicast source reachable-via any
interface Port-channel2
 ip verify unicast source reachable-via any
interface Port-channel3
 ip verify unicast source reachable-via any
end
```

### SrvSW1, SrvSW2

```
conf t
interface Port-channel1
 ip verify unicast source reachable-via any
interface Port-channel2
 ip verify unicast source reachable-via any
interface Port-channel3
 ip verify unicast source reachable-via any
end
```

### Verification

```
show ip interface Port-channel1 | include verify
! IP verify source reachable-via ANY
```

---

# Phase 25 — VACLs (Server Zone Micro-Segmentation)

> **This phase ONLY:** VLAN access-maps on SrvSW1 AND SrvSW2.
> VACLs use inverted logic: ACL `permit` = MATCH, access-map `action` = ALLOW/DROP.

---

### VLAN 20 — Block intra-VLAN (App-Server cannot talk to App-Server-Backup)

#### SrvSW1 and SrvSW2

```
conf t
ip access-list extended MATCH-INTRA-APP
 permit ip 10.20.0.0 0.0.0.255 10.20.0.0 0.0.0.255

vlan access-map VMAP-VLAN20 10
 match ip address MATCH-INTRA-APP
 action drop
vlan access-map VMAP-VLAN20 20
 action forward

vlan filter VMAP-VLAN20 vlan-list 20
end
```

---

### VLAN 21 — File-Server Access (Protocol-Level Micro-Segmentation)

> File-Server (10.21.0.10) runs FTP (vsftpd) — users need FTP access.
> App-Servers need full access (backend file operations).
> IT-Admin needs full access (management).
> Management VLANs need SSH only (remote admin).
> Everyone else blocked.

#### SrvSW1 and SrvSW2

```
conf t
! App-Servers → full IP access (backend)
ip access-list extended MATCH-APP-TO-FILE
 permit ip 10.20.0.0 0.0.0.255 10.21.0.0 0.0.0.255

! IT-Admin → full IP access (management)
ip access-list extended MATCH-ADMIN-TO-FILE
 permit ip 10.13.0.0 0.0.255.255 10.21.0.0 0.0.0.255

! Management VLANs → SSH only
ip access-list extended MATCH-MGMT-TO-FILE
 permit tcp 10.99.0.0 0.0.255.255 10.21.0.0 0.0.0.255 eq 22
 permit ip 10.21.0.0 0.0.0.255 any
! v21 addition: allows File-Server egress traffic (DNS replies, NTP, ICMP)

! User VLANs → FTP only (active + passive mode)
ip access-list extended MATCH-USERS-TO-FILE
 ! FTP control (TCP 21)
 permit tcp 10.10.0.0 0.0.255.255 10.21.0.0 0.0.0.255 eq 21
 permit tcp 10.11.0.0 0.0.255.255 10.21.0.0 0.0.0.255 eq 21
 permit tcp 10.12.0.0 0.0.255.255 10.21.0.0 0.0.0.255 eq 21
 ! FTP data (TCP 20 — active mode)
 permit tcp 10.10.0.0 0.0.255.255 10.21.0.0 0.0.0.255 eq 20
 permit tcp 10.11.0.0 0.0.255.255 10.21.0.0 0.0.0.255 eq 20
 permit tcp 10.12.0.0 0.0.255.255 10.21.0.0 0.0.0.255 eq 20
 ! FTP passive range (TCP 49152-49200)
 permit tcp 10.10.0.0 0.0.255.255 10.21.0.0 0.0.0.255 range 49152 49200
 permit tcp 10.11.0.0 0.0.255.255 10.21.0.0 0.0.0.255 range 49152 49200
 permit tcp 10.12.0.0 0.0.255.255 10.21.0.0 0.0.0.255 range 49152 49200
 ! VoIP/Guest/IoT VLANs — no FTP access
 ! (10.50.x, 10.51.x, 10.52.x not listed = blocked)

! IDS → SNMP + syslog for monitoring
ip access-list extended MATCH-IDS-TO-FILE
 permit udp host 10.40.0.10 10.21.0.0 0.0.0.255 eq snmp
 permit tcp host 10.40.0.10 10.21.0.0 0.0.0.255 eq 22
 permit icmp host 10.40.0.10 10.21.0.0 0.0.0.255

! Intra-VLAN: File-Server ↔ File-Backup (rsync SSH + all replication)
ip access-list extended MATCH-INTRA-FILE
 permit ip 10.21.0.0 0.0.0.255 10.21.0.0 0.0.0.255

! Block everything else to File-Server VLAN
ip access-list extended MATCH-OTHER-TO-FILE
 permit ip any 10.21.0.0 0.0.0.255

vlan access-map VMAP-VLAN21 10
 match ip address MATCH-APP-TO-FILE
 action forward
vlan access-map VMAP-VLAN21 20
 match ip address MATCH-ADMIN-TO-FILE
 action forward
vlan access-map VMAP-VLAN21 30
 match ip address MATCH-MGMT-TO-FILE
 action forward
vlan access-map VMAP-VLAN21 40
 match ip address MATCH-USERS-TO-FILE
 action forward
vlan access-map VMAP-VLAN21 50
 match ip address MATCH-IDS-TO-FILE
 action forward
vlan access-map VMAP-VLAN21 55
 match ip address MATCH-INTRA-FILE
 action forward
vlan access-map VMAP-VLAN21 60
 match ip address MATCH-OTHER-TO-FILE
 action drop
vlan access-map VMAP-VLAN21 70
 action forward

vlan filter VMAP-VLAN21 vlan-list 21
end
```

> **Access summary — VLAN 21 (File-Servers):**
>
> | Source | Access | Ports |
> |--------|--------|-------|
> | App-Servers (10.20.0.x) | Full IP | All (backend operations) |
> | IT-Admin (10.13.x.x) | Full IP | All (management) |
> | Management (10.99.x.x) | SSH only | TCP 22 |
> | General (10.10.x.x) | FTP only | TCP 20, 21, 49152-49200 |
> | Finance (10.11.x.x) | FTP only | TCP 20, 21, 49152-49200 |
> | HR (10.12.x.x) | FTP only | TCP 20, 21, 49152-49200 |
> | IDS (10.40.0.10) | Monitor | SNMP, SSH, ICMP |
> | VoIP (10.50.x.x) | Blocked | — |
> | Guest (10.51.x.x) | Blocked | — |
> | IoT (10.52.x.x) | Blocked | — |
> | Database (10.30.x.x) | Blocked | — |
> | File-Server ↔ File-Bkp | Intra-VLAN | All (rsync, SSH) via sequence 55 |

---

### VLAN 30 — Database Access (Protocol-Level Micro-Segmentation)

> Database-Server (10.30.0.10) runs MariaDB on TCP 3306.
> Only App-Servers and File-Servers should connect — and ONLY on MySQL port.
> IDS needs insert access for network_logs table (also TCP 3306).
> IT-Admin needs SSH for database administration.
> Everyone else blocked completely.

#### SrvSW1 and SrvSW2

```
conf t
! App-Servers → MySQL only (read/write — app_user grants)
ip access-list extended MATCH-APP-TO-DB
 permit tcp 10.20.0.0 0.0.0.255 10.30.0.0 0.0.0.255 eq 3306

! File-Servers → MySQL only (read-only — file_user grants)
ip access-list extended MATCH-FILE-TO-DB
 permit tcp 10.21.0.0 0.0.0.255 10.30.0.0 0.0.0.255 eq 3306

! IDS → MySQL only (insert logs — ids_user grants)
ip access-list extended MATCH-IDS-TO-DB
 permit tcp host 10.40.0.10 10.30.0.0 0.0.0.255 eq 3306
 permit icmp host 10.40.0.10 10.30.0.0 0.0.0.255

! IT-Admin → SSH + MySQL (administration)
ip access-list extended MATCH-ADMIN-TO-DB
 permit tcp 10.13.0.0 0.0.255.255 10.30.0.0 0.0.0.255 eq 22
 permit tcp 10.13.0.0 0.0.255.255 10.30.0.0 0.0.0.255 eq 3306

! Management VLANs → SSH only (remote admin)
ip access-list extended MATCH-MGMT-TO-DB
 permit tcp 10.99.0.0 0.0.255.255 10.30.0.0 0.0.0.255 eq 22

! Catch-all: everything else to DB VLAN
ip access-list extended MATCH-OTHER-TO-DB
 permit ip any 10.30.0.0 0.0.0.255

vlan access-map VMAP-VLAN30 10
 match ip address MATCH-APP-TO-DB
 action forward
vlan access-map VMAP-VLAN30 20
 match ip address MATCH-FILE-TO-DB
 action forward
vlan access-map VMAP-VLAN30 30
 match ip address MATCH-IDS-TO-DB
 action forward
vlan access-map VMAP-VLAN30 40
 match ip address MATCH-ADMIN-TO-DB
 action forward
vlan access-map VMAP-VLAN30 50
 match ip address MATCH-MGMT-TO-DB
 action forward
vlan access-map VMAP-VLAN30 60
 match ip address MATCH-OTHER-TO-DB
 action drop
vlan access-map VMAP-VLAN30 70
 action forward

vlan filter VMAP-VLAN30 vlan-list 30
end
```

> **Access summary — VLAN 30 (Database):**
>
> | Source | Access | Ports | MariaDB user |
> |--------|--------|-------|-------------|
> | App-Servers (10.20.0.x) | MySQL only | TCP 3306 | app_user (SELECT/INSERT/UPDATE/DELETE) |
> | File-Servers (10.21.0.x) | MySQL only | TCP 3306 | file_user (SELECT only) |
> | IDS (10.40.0.10) | MySQL + ICMP | TCP 3306, ICMP | ids_user (INSERT on network_logs) |
> | IT-Admin (10.13.x.x) | SSH + MySQL | TCP 22, 3306 | Direct admin access |
> | Management (10.99.x.x) | SSH only | TCP 22 | Remote admin |
> | General/Finance/HR | Blocked | — | — |
> | VoIP/Guest/IoT | Blocked | — | — |
> | Security zone (10.40.x) | Blocked | — | (except IDS above) |
>
> **Defense-in-depth:** Even if someone bypasses the VACL, MariaDB's `bind-address=10.30.0.10` + per-source-IP user grants + `skip-networking` was disabled only for these specific IPs. Three layers of protection.

---

### VLAN 40 — Security Zone (Protocol-Level Micro-Segmentation)

> VLAN 40 hosts IDS (10.40.0.10), TACACS (10.40.0.60), RADIUS (10.40.0.61),
> PA-VM MGMT (10.40.0.70), FTDv MGMT (10.40.0.71), SW-Security-Mgmt (10.40.0.50).
>
> ⚠ **VACLs are STATELESS.** Unlike ACLs on SVIs, VACLs do not track connections.
> Return traffic must be explicitly permitted. For example, if IDS polls a switch
> via SNMP (10.40.0.10:ephemeral → 10.255.0.x:161), the reply comes back as
> 10.255.0.x:161 → 10.40.0.10:ephemeral — the destination port is NOT 161.
> Rules must match source-port for return traffic, not destination-port.

#### SrvSW1 and SrvSW2

```
conf t
! ============================================================
! FIX #1: Intra-VLAN 40 (all security devices can talk to each other)
! Must be FIRST — otherwise seq 70 catch-all drops intra-VLAN traffic
! IDS ↔ TACACS, IDS ↔ RADIUS, IDS ↔ PA-VM, IDS ↔ FTDv, IDS ↔ SW-Sec-Mgmt
! ============================================================
ip access-list extended MATCH-INTRA-SEC
 permit ip 10.40.0.0 0.0.0.255 10.40.0.0 0.0.0.255

! IT-Admin → full access (security team manages everything here)
ip access-list extended MATCH-ADMIN-TO-SEC
 permit ip 10.13.0.0 0.0.255.255 10.40.0.0 0.0.0.255

! Management VLANs → SSH + HTTPS + IDS dashboards/API
ip access-list extended MATCH-MGMT-TO-SEC
 ! SSH to all security devices
 permit tcp 10.99.0.0 0.0.255.255 10.40.0.0 0.0.0.255 eq 22
 ! HTTPS (firewall GUIs — PA-VM 10.40.0.70, FTDv 10.40.0.71)
 permit tcp 10.99.0.0 0.0.255.255 10.40.0.0 0.0.0.255 eq 443
 ! Grafana (3000)
 permit tcp 10.99.0.0 0.0.255.255 host 10.40.0.10 eq 3000
 ! Prometheus (9090)
 permit tcp 10.99.0.0 0.0.255.255 host 10.40.0.10 eq 9090
 ! Loki (3100)
 permit tcp 10.99.0.0 0.0.255.255 host 10.40.0.10 eq 3100
 ! SNMP Exporter (9116)
 permit tcp 10.99.0.0 0.0.255.255 host 10.40.0.10 eq 9116
 ! NEXUS FastAPI (8000)
 permit tcp 10.99.0.0 0.0.255.255 host 10.40.0.10 eq 8000

! ============================================================
! FIX #4: Switch telemetry — match SOURCE port for replies
! Switch → IDS: src=10.255.0.x:161 dst=10.40.0.10:ephemeral (SNMP reply)
! Switch → IDS: src=10.255.0.x:514 dst=10.40.0.10:ephemeral (syslog is stateless UDP, src port varies)
! ============================================================
ip access-list extended MATCH-SWITCHES-TO-SEC
 ! Syslog from L3 switches (UDP 514 — dst port)
 permit udp 10.255.0.0 0.0.0.255 host 10.40.0.10 eq 514
 ! Syslog from AccSW management SVIs
 permit udp 10.99.0.0 0.0.255.255 host 10.40.0.10 eq 514
 ! Syslog from SW-Security-Mgmt
 permit udp host 10.40.0.50 host 10.40.0.10 eq 514
 ! Syslog from point-to-point link sources
 permit udp 10.0.0.0 0.0.31.255 host 10.40.0.10 eq 514
 ! SNMP traps from loopbacks (UDP 162 — dst port)
 permit udp 10.255.0.0 0.0.0.255 host 10.40.0.10 eq 162
 ! SNMP traps from AccSW management SVIs
 permit udp 10.99.0.0 0.0.255.255 host 10.40.0.10 eq 162
 ! NetFlow/FNF from loopbacks (UDP 2055 — dst port)
 permit udp 10.255.0.0 0.0.0.255 host 10.40.0.10 eq 2055
 ! NetFlow/FNF from AccSW management SVIs (if enabled)
 permit udp 10.99.0.0 0.0.255.255 host 10.40.0.10 eq 2055
 ! SNMP poll replies: switch responds FROM port 161
 ! (IDS polls switch:161, switch replies src-port=161 → IDS:ephemeral)
 permit udp 10.255.0.0 0.0.0.255 eq snmp host 10.40.0.10

! App/File/DB Servers → syslog to IDS only
ip access-list extended MATCH-SERVERS-TO-SEC
 permit udp 10.20.0.0 0.0.0.255 host 10.40.0.10 eq 514
 permit udp 10.21.0.0 0.0.0.255 host 10.40.0.10 eq 514
 permit udp 10.30.0.0 0.0.0.255 host 10.40.0.10 eq 514
 ! DMZ servers syslog (via FTDv → CoreSW → SrvSW)
 permit udp 192.168.100.0 0.0.0.255 host 10.40.0.10 eq 514

! All switches → TACACS authentication (TCP 49)
ip access-list extended MATCH-TACACS-ACCESS
 permit tcp 10.255.0.0 0.0.0.255 host 10.40.0.60 eq 49
 permit tcp 10.99.0.0 0.0.255.255 host 10.40.0.60 eq 49
 permit tcp 10.0.0.0 0.0.31.255 host 10.40.0.60 eq 49

! All switches → RADIUS authentication (UDP 1812/1813)
ip access-list extended MATCH-RADIUS-ACCESS
 permit udp 10.255.0.0 0.0.0.255 host 10.40.0.61 eq 1812
 permit udp 10.255.0.0 0.0.0.255 host 10.40.0.61 eq 1813
 permit udp 10.99.0.0 0.0.255.255 host 10.40.0.61 eq 1812
 permit udp 10.99.0.0 0.0.255.255 host 10.40.0.61 eq 1813
 permit udp 10.0.0.0 0.0.31.255 host 10.40.0.61 eq 1812
 permit udp 10.0.0.0 0.0.31.255 host 10.40.0.61 eq 1813

! ============================================================
! FIX #3: IDS outbound return traffic (VACLs are stateless!)
! IDS makes outbound calls (NTP, DNS, package mirrors, PAN-OS API)
! Replies come back as: external-IP → 10.40.0.10 — caught by catch-all DROP
! Must permit established return traffic patterns
! ============================================================
ip access-list extended MATCH-RETURN-TO-SEC
 ! DNS replies (from DNS server 10.20.0.20, src port 53)
 permit udp host 10.20.0.20 eq domain host 10.40.0.10
 ! NTP replies (from CoreSW1 10.255.0.1, src port 123)
 permit udp 10.255.0.0 0.0.0.255 eq ntp host 10.40.0.10
 ! ICMP replies (ping responses)
 permit icmp any host 10.40.0.10 echo-reply
 permit icmp any host 10.40.0.10 unreachable
 permit icmp any host 10.40.0.10 time-exceeded

! Catch-all: everything else to Security VLAN → DROP
ip access-list extended MATCH-OTHER-TO-SEC
 permit ip any 10.40.0.0 0.0.0.255

! ============================================================
! VLAN ACCESS-MAP — sequence order matters!
! ============================================================
! Seq 5:  Intra-VLAN (FIX #1 — must be first)
! Seq 10: IT-Admin full access
! Seq 20: Management dashboards + SSH
! Seq 30: Switch telemetry (syslog/SNMP/NetFlow)
! Seq 40: Server syslog
! Seq 50: TACACS
! Seq 60: RADIUS
! Seq 65: Return traffic (FIX #3)
! Seq 70: Catch-all DROP
! Seq 80: Egress catch-all (traffic LEAVING VLAN 40 — SNMP polls, DNS, NTP outbound)
! Without seq 80, IDS cannot reach anything outside 10.40.0.0/24!
! ============================================================

vlan access-map VMAP-VLAN40 5
 match ip address MATCH-INTRA-SEC
 action forward
vlan access-map VMAP-VLAN40 10
 match ip address MATCH-ADMIN-TO-SEC
 action forward
vlan access-map VMAP-VLAN40 20
 match ip address MATCH-MGMT-TO-SEC
 action forward
vlan access-map VMAP-VLAN40 30
 match ip address MATCH-SWITCHES-TO-SEC
 action forward
vlan access-map VMAP-VLAN40 40
 match ip address MATCH-SERVERS-TO-SEC
 action forward
vlan access-map VMAP-VLAN40 50
 match ip address MATCH-TACACS-ACCESS
 action forward
vlan access-map VMAP-VLAN40 60
 match ip address MATCH-RADIUS-ACCESS
 action forward
vlan access-map VMAP-VLAN40 65
 match ip address MATCH-RETURN-TO-SEC
 action forward
vlan access-map VMAP-VLAN40 70
 match ip address MATCH-OTHER-TO-SEC
 action drop

vlan access-map VMAP-VLAN40 80
 action forward
vlan filter VMAP-VLAN40 vlan-list 40
end
```

> **Bugs fixed in this revision:**
>
> | # | Bug | Fix |
> |---|-----|-----|
> | 1 | Intra-VLAN 40 dropped (IDS↔TACACS↔RADIUS↔firewalls) | MATCH-INTRA-SEC at seq 5 |
> | 2 | Frontend port: Vite=3000 collides with Grafana=3000 | Removed 5173 ACL; both on 3000 resolved by nginx proxy or moving Vite |
> | 3 | Stateless VACL drops return traffic (DNS/NTP/HTTPS replies) | MATCH-RETURN-TO-SEC at seq 65 |
> | 4 | SNMP poll replies dropped (dst-port ephemeral, not 161) | Changed to `eq snmp` on SOURCE port |
> | 5 | AccSW NetFlow/SNMP from 10.99.x missing | Added 10.99/16 for ports 162 and 2055 |
> | 7 | Seq 80 was incorrectly called dead code | RESTORED — it is the egress catch-all for outbound traffic |
>
> **Access summary — VLAN 40 (Security Zone):**
>
> | Source | Destination | Access | Ports |
> |--------|-------------|--------|-------|
> | Intra-VLAN 40 (10.40.0.x) | All security devices | Full IP | All (seq 5) |
> | IT-Admin (10.13.x.x) | All security devices | Full IP | All |
> | Management (10.99.x.x) | Firewalls | SSH + HTTPS | TCP 22, 443 |
> | Management (10.99.x.x) | IDS dashboards | Grafana/Prom/Loki/API | TCP 3000, 3100, 8000, 9090, 9116 |
> | Switch loopbacks (10.255.0.x) | IDS | Syslog + SNMP traps + NetFlow | UDP 514, 162, 2055 |
> | Switch loopbacks (10.255.0.x) | IDS | SNMP poll replies | UDP src-port 161 |
> | AccSW mgmt (10.99.x.x) | IDS | Syslog + SNMP traps + NetFlow | UDP 514, 162, 2055 |
> | App/File/DB servers | IDS | Syslog only | UDP 514 |
> | All switches | TACACS (10.40.0.60) | Authentication | TCP 49 |
> | All switches | RADIUS (10.40.0.61) | Authentication | UDP 1812, 1813 |
> | DNS/NTP/ICMP replies | IDS | Return traffic | Specific reply patterns |
> | Everyone else | All | **Blocked** | — |
>
> ⚠ **Frontend port collision:** Grafana and Vite both want TCP 3000 on 10.40.0.10.
> Resolve by either: (a) moving Vite to port 5173 in `vite.config.js`, or
> (b) running Grafana on 3000 and serving frontend through nginx reverse proxy on 443.

---

### VACL Verification

```
show vlan access-map
show vlan filter
```

---

# Phase 26 — Extended ACLs with Time-Based Policies

> **This phase ONLY:** Time ranges, extended ACLs, applied to per-building SVIs.
> Applied to **DistSW1–4**.
> All ACLs use `224.0.0.102` (HSRPv2) on line 1.
>
> **Best practice reference:**
> - "Document allowed flows BEFORE assigning VLANs" — build the access matrix first
> - "Least privilege based on role" — each VLAN only reaches what it needs
> - "IoT sensor might only reach its management server" — protocol-restrict IoT
> - "Write the access matrix first" — traffic flow matrix below drives all ACLs
>
> ⚠ **NTP must be working** before applying time-based ACLs. Verify:
> `show ntp status` — must show "synchronized" on all 4 dist switches.
> `show clock` — must show correct time.

---

## Traffic Flow Matrix

> ✅ = Allow  ❌ = Block  ⏰ = Time-restricted  — = N/A

```
Source → Dest │ Gen  │ Fin  │ HR   │ IT   │ Sec  │ Mgmt │ VoIP │Guest │ IoT  │ App  │ File │ DB
──────────────┼──────┼──────┼──────┼──────┼──────┼──────┼──────┼──────┼──────┼──────┼──────┼──────
General       │  ✅  │  ✅  │  ✅  │  ✅  │  ❌  │  ❌  │  ✅  │  ✅  │  ✅  │  ✅  │  ✅  │  ❌
Finance       │  ✅  │  ✅  │  ❌  │  ✅  │  ❌  │  ❌  │  ✅  │  ✅  │  ✅  │  ⏰  │  ⏰  │  ❌
HR            │  ✅  │  ❌  │  ✅  │  ✅  │  ❌  │  ❌  │  ✅  │  ✅  │  ✅  │  ✅  │  ✅  │  ❌
IT-Admin      │  ✅  │  ✅  │  ✅  │  ✅  │  ✅  │  ✅  │  ✅  │  ✅  │  ✅  │  ✅  │  ✅  │  ✅
VoIP          │  ❌  │  ❌  │  ❌  │  ❌  │  ❌  │  —   │  ✅  │  —   │  —   │  ❌  │  ❌  │  ❌
Guest         │  ❌  │  ❌  │  ❌  │  ❌  │  ❌  │  ❌  │  ❌  │  ✅  │  ❌  │  ❌  │  ❌  │  ❌
IoT           │  ❌  │  ❌  │  ❌  │  ❌  │  ❌  │  ❌  │  ❌  │  ❌  │  ✅  │  ⏰  │  ❌  │  ❌
```

> **Design principles applied:**
> - Finance ↔ HR mutually blocked (regulatory separation)
> - Finance → servers restricted to FINANCE-HOURS (7:00-19:00) — reduces off-hours attack window
> - Guest → internet only during BUSINESS-HOURS (7:00-20:00), all internal blocked
> - IoT → App-Server during MAINTENANCE-WINDOW only (protocol-restricted to HTTPS/MQTT)
> - VoIP → VoIP only (complete voice isolation, no data plane access)
> - IT-Admin → full access (principle of least privilege applied to WHO is in the VLAN, not what it can reach)
> - Nobody except IT-Admin → Security zone or Management VLANs
> - Nobody except App/File/IT-Admin → Database

---

## Time Ranges (all 4 dist switches)

> **Best practices:**
> - NTP sync is critical — time ranges rely on router clock
> - `periodic` for recurring schedules, `absolute` for one-time windows
> - Avoid overlapping ranges in the same ACL (each range is in a different ACL — OK)
> - End time includes the last second (7:00 to 19:00 = active until 19:00:59)
> - Always have a fallback deny below time-restricted permits
> - Max 4-5 ranges per device to limit CPU overhead

```
conf t
time-range BUSINESS-HOURS
 periodic weekdays 7:00 to 20:00

time-range FINANCE-HOURS
 periodic weekdays 7:00 to 19:00

time-range MAINTENANCE-WINDOW
 periodic weekdays 8:00 to 18:00
end
```

> **Removed:** EXTENDED-HOURS (7:00-22:00) — was defined but never referenced by any ACL.
> If needed later (e.g., for research labs or after-hours projects), re-add it.

---

## ACL Summary

| ACL | Applied To | Key Rules |
|-----|-----------|-----------| 
| ACL-GENERAL-USERS | Vlan110/210/310/410 | HTTP/HTTPS to App+File, FTP to File, block Sec/Mgmt/DB |
| ACL-FINANCE | Vlan111/211/311/411 | HTTP/HTTPS to App+File during FINANCE-HOURS only, block HR |
| ACL-HR | Vlan112/212/312/412 | HTTP/HTTPS to App+File 24/7, block Finance |
| ACL-IT-ADMIN | Vlan113/213/313/413 | Full access, deny log at end for audit |
| ACL-VOIP | Vlan150/250/350/450 | Voice + Video + Streaming (RTP/SIP/H.323/SCCP/RTSP/RTMP/WebRTC), block data VLANs |
| ACL-GUEST-WIFI | Vlan151/251/351/451 | DNS + HTTP/HTTPS during BUSINESS-HOURS only, block all internal |
| ACL-IOT-DEVICES | Vlan152/252/352/452 | HTTPS/MQTT to App-Server during MAINTENANCE-WINDOW only |
| ACL-MANAGEMENT | Vlan199/299/399/499 | IT-Admin + switch-to-switch (SSH/SNMP/syslog/NTP) |

---

### ACL-GENERAL-USERS

> General users (10.10.x.x) — HTTP/HTTPS to servers, FTP to File-Server, DNS, DHCP.
> No raw IP access to servers (protocol-restricted).

```
conf t
ip access-list extended ACL-GENERAL-USERS
 ! HSRP
 permit udp any host 224.0.0.102 eq 1985
 ! DHCP
 permit udp any any eq bootps
 permit udp any any eq bootpc
 ! DNS
 permit udp any host 10.20.0.20 eq domain
 permit tcp any host 10.20.0.20 eq domain
 ! App-Servers — HTTP/HTTPS only
 permit tcp any 10.20.0.0 0.0.0.255 eq 80
 permit tcp any 10.20.0.0 0.0.0.255 eq 443
 ! File-Servers — FTP only (control + passive)
 permit tcp any 10.21.0.0 0.0.0.255 eq 21
 permit tcp any 10.21.0.0 0.0.0.255 eq 20
 permit tcp any 10.21.0.0 0.0.0.255 range 49152 49200
 ! Block Security, Management, Database
 deny ip any 10.40.0.0 0.0.0.255
 deny ip any 10.99.0.0 0.0.255.255
 deny ip any 10.30.0.0 0.0.0.255
 ! Allow inter-VLAN (Gen↔Finance↔HR↔IT, VoIP, Guest, IoT)
 permit ip any 10.0.0.0 0.255.255.255
 ! Allow internet (after DMZ phase)
 permit ip any any
end
```

---

### ACL-FINANCE

> Finance users (10.11.x.x) — server access during FINANCE-HOURS only.
> HR VLANs blocked (regulatory separation).

```
conf t
ip access-list extended ACL-FINANCE
 ! HSRP
 permit udp any host 224.0.0.102 eq 1985
 ! DHCP
 permit udp any any eq bootps
 permit udp any any eq bootpc
 ! DNS (24/7)
 permit udp any host 10.20.0.20 eq domain
 permit tcp any host 10.20.0.20 eq domain
 ! Block HR VLANs (all buildings)
 deny ip any 10.12.0.0 0.0.255.255
 ! App-Servers — HTTP/HTTPS during finance hours
 permit tcp any 10.20.0.0 0.0.0.255 eq 80 time-range FINANCE-HOURS
 permit tcp any 10.20.0.0 0.0.0.255 eq 443 time-range FINANCE-HOURS
 ! File-Servers — FTP during finance hours
 permit tcp any 10.21.0.0 0.0.0.255 eq 21 time-range FINANCE-HOURS
 permit tcp any 10.21.0.0 0.0.0.255 eq 20 time-range FINANCE-HOURS
 permit tcp any 10.21.0.0 0.0.0.255 range 49152 49200 time-range FINANCE-HOURS
 ! Block Security, Management, Database
 deny ip any 10.40.0.0 0.0.0.255
 deny ip any 10.99.0.0 0.0.255.255
 deny ip any 10.30.0.0 0.0.0.255
 ! Allow inter-VLAN (Gen, IT, VoIP, Guest, IoT — not HR)
 permit ip any 10.0.0.0 0.255.255.255
 ! Allow internet
 permit ip any any
end
```

---

### ACL-HR

> HR users (10.12.x.x) — server access 24/7, Finance VLANs blocked.

```
conf t
ip access-list extended ACL-HR
 ! HSRP
 permit udp any host 224.0.0.102 eq 1985
 ! DHCP
 permit udp any any eq bootps
 permit udp any any eq bootpc
 ! DNS
 permit udp any host 10.20.0.20 eq domain
 permit tcp any host 10.20.0.20 eq domain
 ! Block Finance VLANs (all buildings)
 deny ip any 10.11.0.0 0.0.255.255
 ! App-Servers — HTTP/HTTPS
 permit tcp any 10.20.0.0 0.0.0.255 eq 80
 permit tcp any 10.20.0.0 0.0.0.255 eq 443
 ! File-Servers — FTP
 permit tcp any 10.21.0.0 0.0.0.255 eq 21
 permit tcp any 10.21.0.0 0.0.0.255 eq 20
 permit tcp any 10.21.0.0 0.0.0.255 range 49152 49200
 ! Block Security, Management, Database
 deny ip any 10.40.0.0 0.0.0.255
 deny ip any 10.99.0.0 0.0.255.255
 deny ip any 10.30.0.0 0.0.0.255
 ! Allow inter-VLAN
 permit ip any 10.0.0.0 0.255.255.255
 ! Allow internet
 permit ip any any
end
```

---

### ACL-IT-ADMIN

> IT-Admin (10.13.x.x) — full access to everything. Audit trail via deny log.

```
conf t
ip access-list extended ACL-IT-ADMIN
 ! HSRP
 permit udp any host 224.0.0.102 eq 1985
 ! Full access
 permit ip any any log
end
```

> **Note:** `log` on the permit gives visibility into IT-Admin traffic in syslog.
> In production, consider removing `log` to reduce CPU load — use NetFlow instead.

---

### ACL-VOIP

> VoIP/Video/Streaming (10.50.x.x) — voice, video conferencing, and streaming protocols.
> This VLAN carries both voice AND video/streaming per building.
> Synchronized with Phase 27 QoS port definitions.
> Complete data plane isolation — cannot reach user/server/security VLANs.

```
conf t
ip access-list extended ACL-VOIP
 ! HSRP
 permit udp any host 224.0.0.102 eq 1985
 ! DHCP
 permit udp any any eq bootps
 permit udp any any eq bootpc
 ! DNS (SIP registration + streaming service discovery)
 permit udp any host 10.20.0.20 eq domain
 permit tcp any host 10.20.0.20 eq domain

 ! === VOICE ===
 ! RTP media (UDP 16384-32767) — actual voice/video payload
 permit udp any any range 16384 32767

 ! === SIGNALING ===
 ! SIP (TCP/UDP 5060) — call setup/teardown
 permit udp any any eq 5060
 permit tcp any any eq 5060
 ! H.323 (TCP 1720) — legacy video conferencing
 permit tcp any any eq 1720
 ! SCCP / Skinny (TCP 2000-2002) — Cisco IP phone control
 permit tcp any any range 2000 2002

 ! === VIDEO / STREAMING ===
 ! RTSP (TCP 554) — media streaming control
 permit tcp any any eq 554
 ! WebRTC STUN/TURN (UDP 3478-3497) — NAT traversal for video calls
 permit udp any any range 3478 3497
 permit tcp any any eq 554
 permit tcp any any eq 1935
 permit tcp any any eq 8080
 ! Video conferencing apps (TCP 8000-8999) — Zoom/Teams/WebEx media
 permit tcp any any range 8000 8999
 ! HTTPS (TCP 443) — encrypted video/streaming (YouTube, Teams, WebEx)
 permit tcp any any eq 443
 ! HTTP (TCP 80) — streaming fallback / HLS manifests
 permit tcp any any eq 80
 ! RTMP streaming (TCP 1935) — live video streaming
 permit tcp any any eq 1935
 ! HLS/DASH adaptive streaming (TCP 8080) — alternate HTTP streaming
 permit tcp any any eq 8080

 ! === BLOCK ALL DATA/SERVER/SECURITY VLANs ===
 deny ip any 10.10.0.0 0.0.255.255
 deny ip any 10.11.0.0 0.0.255.255
 deny ip any 10.12.0.0 0.0.255.255
 deny ip any 10.13.0.0 0.0.255.255
 deny ip any 10.20.0.0 0.0.0.255
 deny ip any 10.21.0.0 0.0.0.255
 deny ip any 10.30.0.0 0.0.0.255
 deny ip any 10.40.0.0 0.0.0.255
 deny ip any 10.51.0.0 0.0.255.255
 deny ip any 10.52.0.0 0.0.255.255
 deny ip any 10.99.0.0 0.0.255.255

 ! Allow VoIP/Video to VoIP/Video (all buildings — cross-building calls/streams)
 permit ip any 10.50.0.0 0.0.255.255

 ! Allow internet (after DMZ phase — for cloud video services)
 permit ip any any
end
```

> **Port sync with Phase 27 QoS:**
>
> | Port | Protocol | ACL-VOIP (Phase 26) | QoS Class (Phase 27) |
> |------|----------|--------------------|-----------------------|
> | UDP 16384-32767 | RTP media | ✅ permit | CM-VOICE-IN → DSCP EF |
> | TCP/UDP 5060 | SIP signaling | ✅ permit | CM-SIGNALING-IN → DSCP CS3 |
> | TCP 1720 | H.323 | ✅ permit | CM-SIGNALING-IN → DSCP CS3 |
> | TCP 2000-2002 | SCCP/Skinny | ✅ permit | CM-SIGNALING-IN → DSCP CS3 |
> | TCP 554 | RTSP | ✅ permit | CM-VIDEO-IN → DSCP AF41 |
> | UDP 3478-3497 | WebRTC STUN/TURN | ✅ permit | CM-VIDEO-IN → DSCP AF41 |
> | TCP 8000-8999 | Video conferencing | ✅ permit | CM-VIDEO-IN → DSCP AF41 |
> | TCP 443 | HTTPS video | ✅ permit | CM-VIDEO-IN → DSCP AF41 |
> | TCP 80 | HTTP streaming | ✅ permit | class-default → DSCP 0 |
> | TCP 1935 | RTMP live stream | ✅ permit | CM-VIDEO-IN → DSCP AF41 |
> | TCP 8080 | HLS/DASH alt | ✅ permit | CM-VIDEO-IN → DSCP AF41 |
>
> **Design decision:** `permit ip any any` at the end allows internet access for cloud
> video services (Zoom, Teams, YouTube) after DMZ phase. Before DMZ, traffic to
> non-10.x destinations has no route and is harmlessly dropped. If you want to
> block internet access for VoIP devices, change the last line to `deny ip any any`.

---

### ACL-GUEST-WIFI

> Guest WiFi (10.51.x.x) — DNS + HTTP/HTTPS during business hours only.
> ALL internal networks blocked.

```
conf t
ip access-list extended ACL-GUEST-WIFI
 ! HSRP
 permit udp any host 224.0.0.102 eq 1985
 ! DHCP
 permit udp any any eq bootps
 permit udp any any eq bootpc
 ! DNS (to internal DNS server only)
 permit udp any host 10.20.0.20 eq domain
 ! Block ALL internal networks
 deny ip any 10.0.0.0 0.255.255.255
 ! Allow HTTP/HTTPS to internet during business hours
 permit tcp any any eq 80 time-range BUSINESS-HOURS
 permit tcp any any eq 443 time-range BUSINESS-HOURS
 ! Allow ICMP (for connectivity testing)
 permit icmp any any time-range BUSINESS-HOURS
 ! Block everything else (outside business hours = no access)
 deny ip any any
end
```

> **Tighter than before:** Only HTTP/HTTPS/ICMP to internet — no SSH, no FTP, no raw TCP.
> Guest users can browse web and nothing else.

---

### ACL-IOT-DEVICES

> IoT devices (10.52.x.x) — HTTPS/MQTT to App-Server during maintenance window only.
> "IoT sensor might only reach its management server" — best practice.

```
conf t
ip access-list extended ACL-IOT-DEVICES
 ! HSRP
 permit udp any host 224.0.0.102 eq 1985
 ! DHCP
 permit udp any any eq bootps
 permit udp any any eq bootpc
 ! DNS
 permit udp any host 10.20.0.20 eq domain
 ! App-Server — HTTPS + MQTT during maintenance window only
 permit tcp any 10.20.0.0 0.0.0.255 eq 443 time-range MAINTENANCE-WINDOW
 permit tcp any 10.20.0.0 0.0.0.255 eq 8883 time-range MAINTENANCE-WINDOW
 ! Allow IoT-to-IoT (all buildings — mesh sensor communication)
 permit ip any 10.52.0.0 0.0.255.255
 ! Block everything else
 deny ip any 10.0.0.0 0.255.255.255
 deny ip any any
end
```

> **Port 8883** = MQTT over TLS (standard IoT telemetry protocol).
> IoT devices are the most constrained: only HTTPS + MQTT, only during maintenance,
> only to App-Server. No access to File, Database, Security, Management, or internet.

---

### ACL-MANAGEMENT

> Management VLANs (10.99.x.x) — IT-Admin + switch-to-switch management protocols only.

```
conf t
ip access-list extended ACL-MANAGEMENT
 ! HSRP
 permit udp any host 224.0.0.102 eq 1985
 ! IT-Admin VLANs (full access to management)
 permit ip 10.13.0.0 0.0.255.255 any
 ! Switch-to-switch (loopbacks + point-to-point)
 permit ip 10.255.0.0 0.0.0.255 any
 permit ip 10.0.0.0 0.0.31.255 any
 ! Management-to-management (intra-VLAN)
 permit ip 10.99.0.0 0.0.255.255 10.99.0.0 0.0.255.255
 ! IDS monitoring (SNMP, syslog — from security zone)
 permit udp 10.40.0.0 0.0.0.255 10.99.0.0 0.0.255.255 eq snmp
 permit icmp 10.40.0.0 0.0.0.255 10.99.0.0 0.0.255.255
 ! Block everything else
 deny ip any any
end
```

---

## Applying ACLs to SVIs — DistSW1

```
conf t
interface Vlan110
 ip access-group ACL-GENERAL-USERS in
interface Vlan111
 ip access-group ACL-FINANCE in
interface Vlan112
 ip access-group ACL-HR in
interface Vlan113
 ip access-group ACL-IT-ADMIN in
interface Vlan150
 ip access-group ACL-VOIP in
interface Vlan151
 ip access-group ACL-GUEST-WIFI in
interface Vlan152
 ip access-group ACL-IOT-DEVICES in
interface Vlan199
 ip access-group ACL-MANAGEMENT in
interface Vlan210
 ip access-group ACL-GENERAL-USERS in
interface Vlan211
 ip access-group ACL-FINANCE in
interface Vlan212
 ip access-group ACL-HR in
interface Vlan213
 ip access-group ACL-IT-ADMIN in
interface Vlan250
 ip access-group ACL-VOIP in
interface Vlan251
 ip access-group ACL-GUEST-WIFI in
interface Vlan252
 ip access-group ACL-IOT-DEVICES in
interface Vlan299
 ip access-group ACL-MANAGEMENT in
end
```

> **DistSW2:** Identical to DistSW1 (same VLANs B1+B2).
> **DistSW3, DistSW4:** Same ACLs, different VLAN numbers (310-499 instead of 110-299).

---

## Applying ACLs to SVIs — DistSW3

```
conf t
interface Vlan310
 ip access-group ACL-GENERAL-USERS in
interface Vlan311
 ip access-group ACL-FINANCE in
interface Vlan312
 ip access-group ACL-HR in
interface Vlan313
 ip access-group ACL-IT-ADMIN in
interface Vlan350
 ip access-group ACL-VOIP in
interface Vlan351
 ip access-group ACL-GUEST-WIFI in
interface Vlan352
 ip access-group ACL-IOT-DEVICES in
interface Vlan399
 ip access-group ACL-MANAGEMENT in
interface Vlan410
 ip access-group ACL-GENERAL-USERS in
interface Vlan411
 ip access-group ACL-FINANCE in
interface Vlan412
 ip access-group ACL-HR in
interface Vlan413
 ip access-group ACL-IT-ADMIN in
interface Vlan450
 ip access-group ACL-VOIP in
interface Vlan451
 ip access-group ACL-GUEST-WIFI in
interface Vlan452
 ip access-group ACL-IOT-DEVICES in
interface Vlan499
 ip access-group ACL-MANAGEMENT in
end
```

> **DistSW4:** Identical to DistSW3 (same VLANs B3+B4).

---

## ACL Verification

```
! Verify time ranges are active/inactive as expected
show time-range

! Verify NTP is synchronized (critical for time-based ACLs)
show ntp status
show clock

! Check ACL hit counts
show access-lists ACL-GENERAL-USERS
show access-lists ACL-FINANCE
show access-lists ACL-GUEST-WIFI

! Test from VPC
! General user → App-Server HTTP (should work)
! General user → Database (should fail)
! Finance user → App-Server (should work during FINANCE-HOURS, fail after)
! Guest → internal IP (should fail)
! Guest → internet (should work during BUSINESS-HOURS)
```

# Phase 27 — QoS (CBWFQ + LLQ — Voice, Video, Streaming)

> **This phase ONLY:** QoS ACLs, class-maps, policy-maps for full traffic classification.
> Uses **LLQ** (Low Latency Queuing) for voice, **CBWFQ** (Class-Based Weighted Fair Queuing) for video/signaling/management, **WFQ** for best-effort.
>
> VLAN 150/250/350/450 carries both **voice AND video/streaming** traffic per building.

---

## QoS Design

| Class | DSCP | Queue Type | Bandwidth | Traffic |
|-------|------|-----------|-----------|---------|
| CM-VOICE | EF (46) | **LLQ (priority)** | 10% | RTP voice media (UDP 16384-32767) |
| CM-VIDEO | AF41 (34) | CBWFQ | 15% | Video conferencing, streaming |
| CM-SIGNALING | CS3 (24) | CBWFQ | 5% | SIP, H.323, SCCP signaling |
| CM-NETWORK | CS6 (48) | CBWFQ | 5% | OSPF, HSRP, NTP, SNMP |
| CM-MGMT | CS2 (16) | CBWFQ | 5% | SSH, syslog, NetFlow |
| class-default | 0 | WFQ (fair-queue) | 60% | All other data traffic |

> **LLQ** = strict priority, always serviced first (voice gets zero jitter).
> **CBWFQ** = guaranteed minimum bandwidth per class (video won't starve).
> **WFQ** = fair distribution among all remaining flows (data).

---

## Ingress — Marking at Access Layer

### VoIP/Video Ports (AccSW2, AccSW5, AccSW8, AccSW11 — port e0/3)

> These ports carry voice AND video/streaming traffic from VLAN 150/250/350/450.

```
conf t
! Voice media — RTP
ip access-list extended ACL-VOICE-MEDIA
 permit udp any any range 16384 32767

! Video — common streaming/conferencing ports
ip access-list extended ACL-VIDEO-MEDIA
 permit udp any any range 1024 65535 dscp af41
 permit tcp any any eq 443
 permit tcp any any range 8000 8999
 permit udp any any range 3478 3497
 permit tcp any any eq 554
 permit tcp any any eq 1935
 permit tcp any any eq 8080

! Signaling — SIP, H.323, SCCP
ip access-list extended ACL-SIGNALING
 permit udp any any eq 5060
 permit tcp any any eq 5060
 permit tcp any any eq 1720
 permit tcp any any range 2000 2002

class-map match-all CM-VOICE-IN
 match access-group name ACL-VOICE-MEDIA
class-map match-all CM-VIDEO-IN
 match access-group name ACL-VIDEO-MEDIA
class-map match-all CM-SIGNALING-IN
 match access-group name ACL-SIGNALING

policy-map PM-VOICE-VIDEO-INGRESS
 class CM-VOICE-IN
  set dscp ef
 class CM-VIDEO-IN
  set dscp af41
 class CM-SIGNALING-IN
  set dscp cs3
 class class-default
  set dscp default

interface e0/3
 service-policy input PM-VOICE-VIDEO-INGRESS
end
```

---

### Management Ports (AccSW2, AccSW5, AccSW8, AccSW11 — port e0/2)

> Mark SSH/syslog/SNMP from IT-Admin VPCs.

```
conf t
ip access-list extended ACL-MGMT-TRAFFIC
 permit tcp any any eq 22
 permit udp any any eq syslog
 permit udp any any eq snmp

class-map match-all CM-MGMT-IN
 match access-group name ACL-MGMT-TRAFFIC

policy-map PM-MGMT-INGRESS
 class CM-MGMT-IN
  set dscp cs2
 class class-default
  set dscp default

interface e0/2
 service-policy input PM-MGMT-INGRESS
end
```

---

## Egress — Scheduling on All L3 Port-Channels

> This is where CBWFQ + LLQ actually happens — at the egress of every uplink.

### All 8 L3 Switches (CoreSW1/2, DistSW1–4, SrvSW1/2)

```
conf t
! === Traffic Classes (match by DSCP) ===
class-map match-all CM-VOICE
 match dscp ef
class-map match-all CM-VIDEO
 match dscp af41
class-map match-all CM-SIGNALING
 match dscp cs3
class-map match-all CM-NETWORK
 match dscp cs6
class-map match-all CM-MGMT
 match dscp cs2

! === Egress Policy: LLQ + CBWFQ + WFQ ===
policy-map PM-UPLINK-EGRESS
 class CM-VOICE
  priority percent 10
 class CM-VIDEO
  bandwidth percent 15
 class CM-SIGNALING
  bandwidth percent 5
 class CM-NETWORK
  bandwidth percent 5
 class CM-MGMT
  bandwidth percent 5
 class class-default
  fair-queue
end
```

> **How scheduling works:**
> 1. **CM-VOICE (LLQ 10%)** — always dequeued first, zero delay. If voice uses less than 10%, excess goes to other classes. If voice exceeds 10%, packets are policed (dropped) to protect other traffic.
> 2. **CM-VIDEO (CBWFQ 15%)** — guaranteed 15% bandwidth minimum. During congestion, video gets at least 15%. When no congestion, video can burst higher.
> 3. **CM-SIGNALING/NETWORK/MGMT (CBWFQ 5% each)** — guaranteed minimum for control/management traffic. Prevents OSPF/HSRP starvation during broadcast storms.
> 4. **class-default (WFQ ~60%)** — all remaining data traffic. WFQ ensures fair sharing among flows — a single large download won't starve other users.

---

### CoreSW1, CoreSW2 — Apply to all 7 port-channels

```
conf t
interface Port-channel1
 service-policy output PM-UPLINK-EGRESS
interface Port-channel2
 service-policy output PM-UPLINK-EGRESS
interface Port-channel3
 service-policy output PM-UPLINK-EGRESS
interface Port-channel4
 service-policy output PM-UPLINK-EGRESS
interface Port-channel5
 service-policy output PM-UPLINK-EGRESS
interface Port-channel6
 service-policy output PM-UPLINK-EGRESS
interface Port-channel7
 service-policy output PM-UPLINK-EGRESS
end
```

---

### DistSW1, DistSW2, DistSW3, DistSW4, SrvSW1, SrvSW2 — Apply to 3 port-channels

```
conf t
interface Port-channel1
 service-policy output PM-UPLINK-EGRESS
interface Port-channel2
 service-policy output PM-UPLINK-EGRESS
interface Port-channel3
 service-policy output PM-UPLINK-EGRESS
end
```

---

### QoS Verification

```
! Check ingress marking
show policy-map interface e0/3
! Should show: CM-VOICE-IN → set dscp ef, CM-VIDEO-IN → set dscp af41

! Check egress scheduling
show policy-map interface Port-channel1
! Should show: CM-VOICE priority 10%, CM-VIDEO bandwidth 15%, etc.

! Check class-maps
show class-map

! Check DSCP on live traffic
show ip nbar protocol-discovery
```

---

### QoS Traffic Flow

```
VPC (VoIP/Video) → AccSW e0/3
  PM-VOICE-VIDEO-INGRESS marks:
    RTP → DSCP EF
    Video → DSCP AF41
    SIP → DSCP CS3
    Other → DSCP 0
         │
         ▼
AccSW e0/0 trunk → DistSW
  PM-UPLINK-EGRESS schedules:
    EF → LLQ priority 10% (zero jitter)
    AF41 → CBWFQ 15% (guaranteed bandwidth)
    CS3 → CBWFQ 5%
    CS6 → CBWFQ 5% (OSPF/HSRP)
    CS2 → CBWFQ 5% (SSH/syslog)
    Default → WFQ 60%
         │
         ▼
DistSW Po1/Po2 → CoreSW
  Same PM-UPLINK-EGRESS → same scheduling
         │
         ▼
CoreSW Po6/Po7 → SrvSW
  Same PM-UPLINK-EGRESS → same scheduling
```

## Phase Summary

| Phase | What | Applied To |
|-------|------|------------|
| 22 | SVI Hardening (proxy-arp, redirects) | DistSW1–4, SrvSW1/2 all SVIs |
| 23 | CoPP (control-plane policing) | All 8 L3 switches |
| 24 | uRPF loose mode | All L3 port-channels |
| 25 | VACLs (server micro-segmentation) | SrvSW1 + SrvSW2 |
| 26 | Extended ACLs + time-based | DistSW1–4 per-building SVIs |
| 27 | QoS (CBWFQ + LLQ — Voice, Video, Streaming, Mgmt) | AccSW ingress + all L3 egress |

---

*HORUS — UTCNBOGYOU Enterprise Network — Section E: L3 Security*
*Phases 22–27 · Each phase contains ONLY its own commands*
*v21 Final — May 2026*
---

# Phase 28 — Storm Mitigation (IOL-Compatible)

> **This phase ONLY:** `no ip directed-broadcast` on all SVIs + CoPP broadcast/multicast classes.
> IOL does not support `storm-control`. These L3 mechanisms provide equivalent protection.

---

## Part A — Disable Directed Broadcast on All SVIs

> Blocks Smurf-style broadcast amplification attacks.

### DistSW1

```
conf t
interface Vlan110
 no ip directed-broadcast
interface Vlan111
 no ip directed-broadcast
interface Vlan112
 no ip directed-broadcast
interface Vlan113
 no ip directed-broadcast
interface Vlan150
 no ip directed-broadcast
interface Vlan151
 no ip directed-broadcast
interface Vlan152
 no ip directed-broadcast
interface Vlan199
 no ip directed-broadcast
interface Vlan210
 no ip directed-broadcast
interface Vlan211
 no ip directed-broadcast
interface Vlan212
 no ip directed-broadcast
interface Vlan213
 no ip directed-broadcast
interface Vlan250
 no ip directed-broadcast
interface Vlan251
 no ip directed-broadcast
interface Vlan252
 no ip directed-broadcast
interface Vlan299
 no ip directed-broadcast
end
```

### DistSW2

> Same SVIs as DistSW1 — identical config.

```
conf t
interface Vlan110
 no ip directed-broadcast
interface Vlan111
 no ip directed-broadcast
interface Vlan112
 no ip directed-broadcast
interface Vlan113
 no ip directed-broadcast
interface Vlan150
 no ip directed-broadcast
interface Vlan151
 no ip directed-broadcast
interface Vlan152
 no ip directed-broadcast
interface Vlan199
 no ip directed-broadcast
interface Vlan210
 no ip directed-broadcast
interface Vlan211
 no ip directed-broadcast
interface Vlan212
 no ip directed-broadcast
interface Vlan213
 no ip directed-broadcast
interface Vlan250
 no ip directed-broadcast
interface Vlan251
 no ip directed-broadcast
interface Vlan252
 no ip directed-broadcast
interface Vlan299
 no ip directed-broadcast
end
```

### DistSW3

```
conf t
interface Vlan310
 no ip directed-broadcast
interface Vlan311
 no ip directed-broadcast
interface Vlan312
 no ip directed-broadcast
interface Vlan313
 no ip directed-broadcast
interface Vlan350
 no ip directed-broadcast
interface Vlan351
 no ip directed-broadcast
interface Vlan352
 no ip directed-broadcast
interface Vlan399
 no ip directed-broadcast
interface Vlan410
 no ip directed-broadcast
interface Vlan411
 no ip directed-broadcast
interface Vlan412
 no ip directed-broadcast
interface Vlan413
 no ip directed-broadcast
interface Vlan450
 no ip directed-broadcast
interface Vlan451
 no ip directed-broadcast
interface Vlan452
 no ip directed-broadcast
interface Vlan499
 no ip directed-broadcast
end
```

### DistSW4

> Same SVIs as DistSW3 — identical config.

```
conf t
interface Vlan310
 no ip directed-broadcast
interface Vlan311
 no ip directed-broadcast
interface Vlan312
 no ip directed-broadcast
interface Vlan313
 no ip directed-broadcast
interface Vlan350
 no ip directed-broadcast
interface Vlan351
 no ip directed-broadcast
interface Vlan352
 no ip directed-broadcast
interface Vlan399
 no ip directed-broadcast
interface Vlan410
 no ip directed-broadcast
interface Vlan411
 no ip directed-broadcast
interface Vlan412
 no ip directed-broadcast
interface Vlan413
 no ip directed-broadcast
interface Vlan450
 no ip directed-broadcast
interface Vlan451
 no ip directed-broadcast
interface Vlan452
 no ip directed-broadcast
interface Vlan499
 no ip directed-broadcast
end
```

### SrvSW1, SrvSW2

```
conf t
interface Vlan20
 no ip directed-broadcast
interface Vlan21
 no ip directed-broadcast
interface Vlan30
 no ip directed-broadcast
interface Vlan40
 no ip directed-broadcast
end
```

---

## Part B — CoPP Broadcast/Multicast Classes

> Add explicit broadcast and multicast policing to existing COPP-POLICY.
> Applied to **all 8 L3 switches**.

### All 8 L3 Switches (CoreSW1/2, DistSW1–4, SrvSW1/2)

```
conf t
ip access-list extended COPP-BROADCAST
 permit ip any host 255.255.255.255
ip access-list extended COPP-MULTICAST
 permit ip any 224.0.0.0 15.255.255.255

class-map match-all CM-BROADCAST
 match access-group name COPP-BROADCAST
class-map match-all CM-MULTICAST
 match access-group name COPP-MULTICAST

! Add to existing COPP-POLICY (before class-default)
policy-map COPP-POLICY
 class CM-BROADCAST
  police rate 64000 bps burst 8000 bytes
   conform-action transmit
   exceed-action drop
 class CM-MULTICAST
  police rate 64000 bps burst 8000 bytes
   conform-action transmit
   exceed-action drop
end
```

---

### Verification

```
show ip interface Vlan110 | include broadcast
! Should show: IP directed-broadcast is disabled

show policy-map control-plane
! Should show CM-BROADCAST and CM-MULTICAST classes with counters
```

---

## IOL-Compatible Storm Defense Summary (8 Layers)

| Layer | Feature | Phase | Protects Against |
|-------|---------|-------|------------------|
| 1 | Port Security max 2 | 18 | MAC flooding → unknown unicast storm |
| 2 | Rapid-PVST+ + BPDU Guard | 5 | L2 loops → broadcast storm |
| 3 | Loop Guard on uplinks | 3 | Unidirectional link → loop storm |
| 4 | CoPP class-default 256kbps | 23 | CPU protection from all floods |
| 5 | Native VLAN 999 + dot1q tag | 2,3 | Double-tagging broadcast amplification |
| 6 | DHCP snooping rate-limit 15 | 22 (Sec D) | DHCP starvation floods |
| 7 | no ip directed-broadcast | 28 (here) | Smurf-style broadcast amplification |
| 8 | CoPP broadcast/multicast | 28 (here) | Broadcast/multicast CPU flooding |

---

## Updated Phase Summary — Section E

| Phase | What | Applied To |
|-------|------|------------|
| 22 | SVI Hardening (proxy-arp, redirects) | DistSW1–4, SrvSW1/2 all SVIs |
| 23 | CoPP (control-plane policing) | All 8 L3 switches |
| 24 | uRPF loose mode | All L3 port-channels |
| 25 | VACLs (server micro-segmentation) | SrvSW1 + SrvSW2 |
| 26 | Extended ACLs + time-based | DistSW1–4 per-building SVIs |
| 27 | QoS (CBWFQ + LLQ — Voice, Video, Streaming, Mgmt) | AccSW ingress + all L3 egress |
| 28 | Storm Mitigation (no ip directed-broadcast + CoPP bcast/mcast) | All L3 SVIs + CoPP |

---

*HORUS — UTCNBOGYOU Enterprise Network — Section E: L3 Security*
*Phases 22–28 · Each phase contains ONLY its own commands*
*v21 Final — May 2026*
