# HORUS Project — Final Config Audit Report v2

## Complete Session Summary — All Changes, Decisions, and Remaining Items

**Date:** May 26, 2026
**Devices Audited:** CoreSW1, CoreSW2, DistSW1, DistSW2, DistSW3, DistSW4, SrvSW1, SrvSW2, SW-Security-Mgmt, IntFW, DMZ-SW-1
**Total Recommendations:** 49 items across config changes, documentation fixes, deferred enhancements, and defense preparation

---

> ## ⏩ UPDATE — 2026-06-29 (state since this May-26 audit)
> This audit is a point-in-time record. Several items below have since been **resolved**; the entries here supersede the stale text further down:
> - **DMZ-SW-1 PVLAN (items 3.4, 5.6):** ✅ **RESOLVED** — the private VLAN (primary 100 / isolated 101) is now fully **operational and live-verified (2026-06-21)**. Server ports are PVLAN-isolated, the firewall uplink is promiscuous; web↔mail is blocked while web→gateway egresses. The earlier failure was an incomplete apply (VLAN 101 was never created).
> - **WireGuard (item 4.7):** ✅ **OBSOLETE** — WireGuard was retired; the branch and remote-access VPNs now terminate as **IPsec/IKEv2** on the Palo Alto PA-VM, so the MASQUERADE-removal task no longer applies.
> - **Device count (item 5.7):** ✅ **RESOLVED** — the stale Section G4 (FTDv) doc was removed; the authoritative count is **80**.
> - **Duplicate docs (item 5.2):** ✅ **DONE** — superseded/duplicate section files removed (G4 FTDv, G1 WireGuard branch, v19→v21 Maps & DMZ, May-26 PA-VM summary).
> - **IDS & Kali connectivity:** both no longer use a direct cloud NIC; they reach the internet **through the campus network** (so their traffic is monitored). Kali sits on the **IT-Admin VLAN 113** for end-to-end detection testing.

---

# SECTION 1 — APPLIED AND VERIFIED ✅ (18 items)

All changes below are confirmed in live running-configs and saved to NVRAM.

## 1.1 DistSW1 Hostname Fixed
- **Before:** `hostname DisrSW1` (missing "t")
- **After:** `hostname DistSW1` ✅
- **Impact:** OSPF neighbor tables, syslog, SNMP, DNS, Prometheus now show correct name

## 1.2 Base Hardening on 5 Devices
Applied to CoreSW1, CoreSW2, DistSW1, DistSW2, SW-Security-Mgmt:
- `service password-encryption` ✅
- `service sequence-numbers` ✅
- `username UTCNBOGYOU privilege 15 secret` ✅
- `ip ssh version 2` ✅
- `login block-for 120 attempts 3 within 60` ✅
- `banner motd` (AUTHORIZED ACCESS ONLY) ✅
- `exec-timeout 5 0` on VTY ✅
- `transport input ssh` on VTY ✅
- `errdisable recovery cause bpduguard` ✅
- `errdisable recovery cause security-violation` ✅
- `no ip http server` (already present) ✅
- Now matches DistSW3, DistSW4, SrvSW1, SrvSW2 consistency

## 1.3 CoreSW1 Default Routes — Duplicate Removed
- **Before:** Two defaults — `ip route 0.0.0.0 0.0.0.0 10.0.200.1 track 2` + `ip route 0.0.0.0 0.0.0.0 10.0.200.1` (untracked)
- **After:** Only tracked route remains: `ip route 0.0.0.0 0.0.0.0 10.0.200.1 track 2` ✅
- **Method:** `no ip route 0.0.0.0 0.0.0.0 10.0.200.1` (removes both), then `ip route 0.0.0.0 0.0.0.0 10.0.200.1 track 2` (re-adds tracked only)
- **IOS Lesson Learned:** `no ip route 0.0.0.0 0.0.0.0 X.X.X.X` removes ALL matching defaults regardless of track parameter
- **Tested:** DHCP working ✅, ping to DMZ web server (192.168.100.10) working ✅

## 1.4 CoreSW2 Default Routes — Duplicate Removed
- **Before:** `ip route 0.0.0.0 0.0.0.0 10.0.201.5 track 2` + `ip route 0.0.0.0 0.0.0.0 10.0.201.5`
- **After:** Only tracked route: `ip route 0.0.0.0 0.0.0.0 10.0.201.5 track 2` ✅
- **Tested:** DHCP + end-to-end connectivity verified ✅

## 1.5 CoreSW1 Passive-Interface e4/1 Cleanup
- **Before:** `no passive-interface Ethernet4/1` (stale — port shutdown/unused)
- **After:** Removed from non-passive list ✅
- e4/1 itself: `description UNUSED`, `no ip address`, `shutdown` ✅

## 1.6 SrvSW1 RSPAN Session 1 Updated
- **Before:** `source interface Po1, Po2, Po3` (only port-channels, missing server access ports)
- **After:** `source interface e2/0, e2/1, e2/2, Po2, Po3 both` ✅
- **Note:** IOS displays as `Et2/0 - 10` (range expansion) — functionally correct, mirrors e2/0 (App-Server), e2/1 (File-Server), e2/2 (App-Server-Bkp) + Po2/Po3 uplinks
- Po1 (inter-server) removed — was undocumented addition ✅

## 1.7 SrvSW2 RSPAN Session 1 Updated
- **Before:** `source interface Po1, Po2, Po3`
- **After:** `source interface e2/0, e2/1, e2/3, Po2, Po3 both` ✅
- **Note:** IOS displays as `Et2/0 - 9, Et2/3` — mirrors e2/0 (Database), e2/1 (File-Bkp), e2/3 (DNS) + Po2/Po3 uplinks
- e2/2 (SW-Security-Mgmt trunk) included in range — captures security zone traffic as bonus

## 1.8 SW-Security-Mgmt Session 2 Updated
- **Before:** `source interface Et2/0` (RADIUS port — being removed)
- **After:** `source interface Et0/2, Et1/0 both` → dest remote vlan 100 ✅
- e0/2 = IDS management (10.40.0.10) — captures all monitoring traffic
- e1/0 = PA-VM management (10.40.0.70) — captures firewall admin traffic
- **Defense value:** "Session 1 captures data-plane traffic. Session 2 captures management-plane traffic. The ML model monitors both planes, including itself."

## 1.9 SrvSW2 Stale COUNT-DMZ-OUT Removed
- **Before:** `ip access-group COUNT-DMZ-OUT in` on Vlan20 + ACL with `permit ip any any`
- **After:** Both ACL and interface binding removed ✅
- Was leftover debug ACL from DMZ troubleshooting

## 1.10 SrvSW1/SrvSW2 Stale MATCH-ALLOWED-TO-SEC Removed
- **Before:** ACL referencing old loopback IPs (1.1.1.1 through 8.8.8.8)
- **After:** `no ip access-list extended MATCH-ALLOWED-TO-SEC` on both switches ✅
- Was not referenced by any VLAN access-map — purely stale config

## 1.11 DistSW1/DistSW2 ip flow-cache timeout active 1
- **Before:** Missing on DistSW1 and DistSW2
- **After:** `ip flow-cache timeout active 1` on both ✅
- Now matches DistSW3/DistSW4/CoreSW1/CoreSW2/SrvSW1/SrvSW2

## 1.12 DistSW1/DistSW2 switchport nonegotiate on Trunk Ports
- **Before:** Missing on e1/0-e1/2, e2/0-e2/2 (both switches)
- **After:** `switchport nonegotiate` on all trunk ports ✅
- Now matches DistSW3/DistSW4 consistency (Phase 17 DTP Disable)

## 1.13 SrvSW1 Empty Port-Channels Removed
- **Before:** Empty Po4/Po5/Po6/Po7 (auto-created by IOS, no members)
- **After:** `no interface Port-channelX` for all four ✅
- Reduces config clutter

## 1.14 IntFW max-metric router-lsa on-startup 60
- **Before:** Missing (all 8 campus switches had it)
- **After:** Added under `router ospf 1` ✅
- Prevents IntFW from becoming transit path during boot

## 1.15 IntFW max-lsa 1000 warning-only
- **Before:** Missing
- **After:** Added under `router ospf 1` ✅
- Matches campus switch consistency

## 1.16 IntFW Config Saved
- `write memory` ✅
- NVRAM updated — interfaces survive EVE-NG restart
- **Critical lesson:** IntFW interfaces go `administratively down` after EVE-NG restart unless config is saved

## 1.17 TACACS/RADIUS Removal
- SW-Security-Mgmt e1/3: VLAN 999, shutdown, description "AVAILABLE-was-TACACS" ✅
- SW-Security-Mgmt e2/0: VLAN 999, shutdown, description "AVAILABLE-was-RADIUS" ✅
- MATCH-TACACS-ACCESS and MATCH-RADIUS-ACCESS ACLs deleted ✅
- VMAP-VLAN40 rebuilt without seq 50/60 (TACACS/RADIUS entries) ✅
- DNS records for TACACS/RADIUS removed from dnsmasq ✅

## 1.18 SW-Security-Mgmt e1/1 (FTDv) Blackholed
- **Before:** `switchport access vlan 40`, description "FTDv-MGMT_10.40.0.71"
- **After:** VLAN 999, shutdown, description "AVAILABLE-was-FTDv-MGMT" ✅

---

# SECTION 2 — CONFIRMED NOT NEEDED ⛔ (3 items)

## 2.1 OSPF Area Ranges for Cross-Building Subnets
- **Decision:** DO NOT APPLY — PROVEN DANGEROUS
- **What happened:** Applied `area range` on all 4 DistSWs → created Null0 discard routes → black-holed traffic to backup/cross-connect subnets → complete DHCP failure
- **Root cause:** `area range` on IOL installs `ip route X.X.X.X/24 Null0` on the ABR. When the ABR also serves as backup gateway for that subnet (cross-connect topology), traffic gets discarded into Null0 instead of being routed
- **Current state:** All area ranges removed, only original B1/B2/B3/B4 ranges remain (matching documentation)

## 2.2 DHCP Snooping Trust on DistSW1/DistSW2 Cross-Connects
- **Decision:** NOT NEEDED
- **Reason:** DHCP snooping is DISABLED globally on DistSW1 and DistSW2 (`show ip dhcp snooping` → "Switch DHCP snooping is disabled"). Adding trust on cross-connect ports does nothing when snooping isn't running
- **DHCP snooping runs on AccSWs only** (access layer) — correct placement per Phase 20

## 2.3 DHCP Snooping Trust on DistSW3/DistSW4
- **Status:** Trust entries exist on cross-connect ports (e2/0-e2/2 on DistSW3, e1/3-e2/1 on DistSW4)
- **But:** Snooping is DISABLED globally on both switches
- **Impact:** Trust entries are cosmetic leftovers — harmless but non-functional

---

# SECTION 3 — REMAINING CONFIG CHANGES (5 items)

These are optional improvements identified in the final audit. None affect network functionality.

## 3.1 CoreSW2 e4/1 Shutdown (Cosmetic)
```
conf t
interface Ethernet4/1
 description UNUSED
 shutdown
end
write memory
```
- Matches CoreSW1 e4/1 pattern
- Risk: Zero

## 3.2 SrvSW1 RSPAN Fix Range Syntax (Cosmetic)
- **Current:** `monitor session 1 source interface Et2/0 - 10` (IOS range expansion)
- **Expected:** `monitor session 1 source interface e2/0, e2/1, e2/2, Po2, Po3`
- **Impact:** Functionally identical — non-existent ports in range are ignored
```
conf t
no monitor session 1
monitor session 1 source interface e2/0, e2/1, e2/2, Po2, Po3 both
monitor session 1 destination remote vlan 100
end
write memory
```

## 3.3 SrvSW2 RSPAN Fix Range Syntax (Cosmetic)
- **Current:** `monitor session 1 source interface Et2/0 - 9, Et2/3`
- **Expected:** `monitor session 1 source interface e2/0, e2/1, e2/3, Po2, Po3`
```
conf t
no monitor session 1
monitor session 1 source interface e2/0, e2/1, e2/3, Po2, Po3 both
monitor session 1 destination remote vlan 100
end
write memory
```

## 3.4 DMZ-SW-1 PVLAN Fix (Significant)
> **✅ RESOLVED 2026-06-21** — PVLAN isolation is now operational and verified (VLAN 101 created; web↔mail blocked, web→gateway works). The original analysis below is kept for context.
- **Problem:** Documentation claims PVLAN isolation but it's not functional
- VLAN 101 (isolated) referenced in `private-vlan association 101` but never defined
- Server ports use `switchport access vlan 100` not `switchport private-vlan host-association`
- **Impact:** All DMZ servers can communicate directly on VLAN 100 — no lateral movement prevention
- **Fix:** Either implement full PVLAN config or update documentation to note simplification
- **Risk:** Medium — PVLAN config changes could disrupt DMZ connectivity

## 3.5 SrvSW1 Static /32 Routes — Verify Intent
- SrvSW1 has 10 host routes pointing server IPs to SrvSW2 via Po1 (10.0.22.2):
  - 10.20.0.10, .11, .20, .253 (App/DNS servers + SrvSW2 real IP)
  - 10.21.0.10, .11, .253 (File servers + SrvSW2 real IP)
  - 10.30.0.10, .253 (Database + SrvSW2 real IP)
  - 10.40.0.253 (SrvSW2 security SVI)
- **Purpose unclear:** May force traffic through monitored Po1 path, or may be stale
- **Action:** Verify with project creator before removing

---

# SECTION 4 — DEFERRED ENHANCEMENTS (8 items)

These are documented in the Solutions and Technical Solutions files. Too risky to apply before defense.

## 4.1 OSPF Area Redesign (One Area Per Building)
- Move B2 SVIs from Area 1 to Area 2 on DistSW1, move B1 SVIs from Area 2 to Area 1 on DistSW2, etc.
- **Risk:** Requires `clear ip ospf process` on all 4 DistSWs simultaneously
- **Status:** Full config in HORUS_Technical_Solutions.md

## 4.2 ISC DHCP Failover (Replace dnsmasq Split-Scope)
- Replace dnsmasq with ISC DHCP server for native failover protocol
- **Risk:** DHCP server replacement — test with one VLAN first
- **Status:** Full config in HORUS_Technical_Solutions.md

## 4.3 Area 5 Totally Stubby
- Add `area 5 stub no-summary` on SrvSW1/SrvSW2
- **Risk:** Zero — no other OSPF speakers in Area 5
- **Defense answer:** "Area 5 has no other OSPF routers besides the two ABRs. Making it totally stubby generates a default route nobody receives."

## 4.4 DistSW1-4 HSRP Tracking with IP SLA
- Add IP SLA probes to both core switches, boolean AND track, HSRP decrement 60
- **Risk:** Low but adds complexity to all 4 DistSWs
- **Status:** Full config in HORUS_Solutions.md (Issue #10)

## 4.5 Guest WiFi Isolation ACL
- Add GUEST-RESTRICT ACL blocking RFC1918 access, allowing only DNS + internet
- Apply to Vlan151/251/351/451 on all DistSWs
- **Status:** Full config in HORUS_Solutions.md (Issue #11)

## 4.6 Enhanced IP SLA Target (Probe Through IntFW to PA-VM)
- Change CoreSW1/CoreSW2 IP SLA 2 target from IntFW interface (10.0.200.1) to PA-VM TRUST interface (10.0.103.1)
- Detects both IntFW failure AND IntFW-to-PA-VM link failure
- **Status:** Full config in HORUS_Solutions.md (Issue #6)

## 4.7 WireGuard MASQUERADE Removal
- Remove NAT on VPN server, add static routes on PA-VM and IntFW for tunnel subnets
- Preserves branch source IPs for IDS attribution
- **Status:** Full config in HORUS_Solutions.md (Issue #8)

## 4.8 IntFW SNMP Trap Cleanup
- Remove ~80 irrelevant `snmp-server enable traps` lines (gdoi, ike, ipsec, mpls, etc.)
- Cosmetic — reduces config size, prevents unnecessary trap traffic

---

# SECTION 5 — DOCUMENTATION-ONLY FIXES (7 items)

No config changes needed — update written documentation only.

## 5.1 Section A Header Phase Numbers
- **Current:** References Phase 13 (Base Hardening), Phase 14 (Port Security), Phase 15 (CDP/LLDP)
- **Correct:** Phase 16, 17, 18, 19 respectively

## 5.2 Phase Number Collisions
- D22-24 vs E22-24, F28 vs E28, F33 vs G33
- **Fix:** Renumber sequentially (1-45) or add section prefix (D-22, E-22)

## 5.3 Section E Phase 24 — v21 uRPF Removal Note
- Add: "v21 UPDATE: uRPF removed from all inter-switch Port-Channel interfaces. IOL loose-mode uRPF with only a default route drops DMZ traffic."

## 5.4 Phase 28 — Document SW-Security-Mgmt Session 2
- Add documentation for session 2 mirroring e0/2 (IDS) + e1/0 (PA-VM) management ports

## 5.5 MATCH-MGMT-TO-FILE — Document v21 Addition
- `permit ip 10.21.0.0 0.0.0.255 any` was added in v21 but Section E Phase 25 not updated

## 5.6 DMZ-SW-1 PVLAN Status
- Update docs to reflect actual flat VLAN 100 config (not functional PVLANs)
- Or document that PVLANs were simplified for lab environment

## 5.7 Device Count Verification
- Network Maps says 80, Section G4 says 76
- Correct count is 80 (includes honeypot, Branch-WG, Branch-SW, Windows VM)

---

# SECTION 6 — DEFENSE PREPARATION (8 verbal answers)

## 6.1 IOL Proxy-ARP Requirement
"IOL L3 images have a known ARP resolution bug where inter-VLAN routing fails unless both proxy-arp AND local-proxy-arp are enabled. On production Catalyst hardware, both would be disabled as a security best practice."

## 6.2 OSPF Area Design (One Area Per ABR)
"I chose one area per ABR to keep the totally stubby design simple. Each distribution switch is the sole ABR for its area — one default route injection point, no intra-area OSPF adjacencies over L2 trunks. The core sees both buildings' subnets from two separate ABRs, giving independent failover paths."

## 6.3 Area 5 Not Totally Stubby
"Area 5 has no other OSPF routers besides the two ABRs. Making it totally stubby would generate a default route that nobody receives. The area range statements already summarize server subnets into Area 0. There's no benefit to changing it."

## 6.4 DHCP Split-Scope Failover
"In production, I would use ISC DHCP with failover protocol for real-time lease coordination. The split-scope approach was chosen because dnsmasq doesn't support failover protocol. The DAI impact during failover is temporary — one renewal cycle maximum."

## 6.5 FTDv default-information originate always Black Hole
"The `always` keyword means FTDv advertises the default route even if its own upstream link fails. IP SLA 2 on CoreSW1/CoreSW2 tracks IntFW reachability. If the tracked route is removed, the OSPF-learned default (AD 110) remains but the static (AD 1) is withdrawn."

## 6.6 Honeypot vs Zone Protection
"Zone protection blocking port scans is security-first. A slow, targeted attacker who avoids scan detection still reaches the honeypot. Zone protection catches noisy automated scanners; the honeypot catches careful ones. They complement each other."

## 6.7 RSPAN Bandwidth Impact
"In production with high traffic, I would use ERSPAN (L3 routed), selective RSPAN (ACL-matched), dedicated mirror links, or a NetFlow-only approach. The lab traffic volume doesn't cause congestion on the RSPAN trunk."

## 6.8 Single Password
"The single password is a deliberate lab simplification. In production, each protocol and device would use unique credentials managed by the TACACS+ server — which this project has deployed but simplified for the lab."

---

# SECTION 7 — CRITICAL OPERATIONAL NOTES

## 7.1 EVE-NG Restart Procedure
After any EVE-NG restart:
1. Wait 3-5 minutes for OSPF reconvergence and LACP port-channels
2. Restart dnsmasq on BOTH DHCP servers:
```
rc-service dnsmasq restart  # On 10.20.0.10 (App-Server)
rc-service dnsmasq restart  # On 10.20.0.11 (App-Server-Backup)
```
3. dnsmasq enters stale state after VM reboot — processes are "started" but don't handle relay packets until restarted

## 7.2 IOS Behaviors Discovered
- `no ip route 0.0.0.0 0.0.0.0 X.X.X.X` removes ALL matching defaults regardless of `track` parameter
- `area range` on IOL creates Null0 discard routes — dangerous for cross-connect backup subnets
- IntFW (IOSv) interfaces go `administratively down` after EVE-NG restart unless config saved with `write memory`
- RSPAN source `interface e2/0, e2/1, e2/2` may display as `Et2/0 - 10` (range expansion) — functionally correct

## 7.3 Network Health Verification Commands
```
! DHCP test (any VPC):
dhcp

! End-to-end connectivity:
ping 192.168.100.10

! OSPF adjacencies (any L3 switch):
show ip ospf neighbor

! Default route chain:
show ip route 0.0.0.0

! HSRP status:
show standby brief

! RSPAN verification:
show monitor session all
```

---

# SECTION 8 — SUMMARY STATISTICS

| Category | Count | Status |
|----------|-------|--------|
| Config changes applied and verified | 18 | ✅ Complete |
| Confirmed not needed | 3 | ⛔ Documented |
| Remaining optional config changes | 5 | 🔧 Available |
| Deferred enhancements | 8 | 📋 Documented with full configs |
| Documentation-only fixes | 7 | 📝 No config needed |
| Defense verbal answers | 8 | 🎓 Prepared |
| **Total items tracked** | **49** | |

## End-to-End Verification Results
- DHCP: Working ✅ (VPC gets IP 10.50.1.95/24 GW 10.50.1.254)
- Ping to DMZ Web Server: Working ✅ (192.168.100.10 reachable from VPC)
- Full trace path: VPC → DistSW2 → CoreSW2 → IntFW → PA-VM → DMZ → Web Server ✅
- OSPF: All adjacencies FULL ✅
- Default route chain: Complete from ISP to VPC ✅
- All configs saved to NVRAM ✅

---

*HORUS Project — Final Config Audit Report v2*
*Complete session documentation — May 26, 2026*
*49 items tracked across 11 devices*
