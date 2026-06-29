# HORUS Project — UTCNBOGYOU Enterprise Network
> *An AI-Powered Enterprise Network Architecture with Protocol-Level Micro-Segmentation and XGBoost-Based Intrusion Detection*

---

# HORUS — UTCNBOGYOU Enterprise Network — Section F: Monitoring & IDS

**RSPAN · SNMPv3 · Syslog · NetFlow · IDS (Ubuntu Desktop)**
**Grafana · Prometheus · Loki · Promtail · NEXUS SOC (FastAPI + XGBoost)**
**Each phase contains ONLY its own commands**

> **This section covers:**
> - Phase 28 — RSPAN (Enhanced — Server + Cross-Zone Traffic)
> - Phase 29 — SNMPv3 (Role-Based with Restricted MIB Views)
> - Phase 30 — Syslog (All 21 switches)
> - Phase 31 — Flexible NetFlow FNF (All 8 L3 switches)
> - Phase 32 — IDS Setup (Ubuntu Desktop — 10.40.0.10)
> - Phase 33 — NEXUS Application Stack (FastAPI + capture + frontend) **[added 2026-05-04]**
>
> **Bug fixes 2026-05-04** flagged inline with `⚠ FIX`. Driven by the loopback-migration session where we found rsyslog/snmpv3-trap/snmp_exporter/nfdump misconfigurations.

---

# Phase 28 — RSPAN (Enhanced — Server + Cross-Zone Traffic)

> **This phase ONLY:** RSPAN source/destination sessions on SrvSW1, SrvSW2, SW-Security-Mgmt.
>
> **Enhancement:** In addition to server access ports, we mirror the **uplink port-channels** (Po2/Po3) on both server switches. Since ALL cross-zone traffic in the network passes through the core → server switch path, this captures ~90% of all network traffic at packet level — including building-to-server, server-to-building, and inter-building traffic.
>
> **IOL limitation:** ERSPAN (GRE-encapsulated SPAN) is NOT supported on IOL. RSPAN can only travel over L2 trunks. The L2 path is: SrvSW1/SrvSW2 → trunk → SW-Security-Mgmt → e0/3 → IDS ens4.
>
> **The remaining ~10%** (intra-building traffic that stays within one DistSW) is covered by NetFlow on distribution SVIs (Phase 31).

---

## Coverage Analysis

```
                    What RSPAN captures (via uplink Po2/Po3):

 Building user → App-Server     ✅  (routed through core → SrvSW Po2/Po3)
 Building user → File-Server    ✅  (routed through core → SrvSW Po2/Po3)
 Building user → Database       ✅  (routed through core → SrvSW Po2/Po3)
 DHCP reply → Building user     ✅  (leaves server zone via Po2/Po3)
 B1 user → B3 user (cross-bldg) ✅  (routed through core, passes SrvSW Po2/Po3)
 Server ↔ Server (same VLAN)    ✅  (captured via e2/x access ports)
 DNS queries → DNS server       ✅  (routed through core → SrvSW Po2/Po3)

                    What RSPAN misses (covered by NetFlow):

 B1 user → B1 user (same dist)  ❌  (stays local on DistSW1, never reaches core)
 Intra-VLAN same-switch traffic  ❌  (L2 forwarded, never routed)
```

> **For the ML model:** nfstream sniffs ens4 (RSPAN) and computes the full 89 CICFlowMeter features per flow. This feeds the XGBoost model via `/predict/batch`. NetFlow provides flow-summary metadata (~30 fields) for Grafana dashboards and top-talker analysis — it cannot generate the 89 features the model needs.

---

## Step 1 — RSPAN VLAN must exist on every transit switch

> ⚠ **Prerequisite.** VLAN 100 must be defined with `remote-span` on **every switch the RSPAN VLAN traverses** (SrvSW1, SrvSW2, SW-Security-Mgmt) — otherwise the mirrored frames hit a black hole and ens4 RX stays at 0. This was already done in Phase 2 (all 21 switches), but verify:

```
conf t
vlan 100
 name RSPAN-IDS
 remote-span
end
```

> VLAN 100 does NOT need to traverse Core or Distribution switches — the RSPAN path is entirely L2 between SrvSW1/SrvSW2 and SW-Security-Mgmt via their direct trunk links.

---

## Step 2 — RSPAN Source Sessions

### SrvSW1

```
conf t
no monitor session 1
monitor session 1 source interface e2/0, e2/1, e2/2, Port-channel2, Port-channel3 both
monitor session 1 destination remote vlan 100
end
```

> **Sources:**
> - e2/0 = App-Server (10.20.0.10) — VLAN 20
> - e2/1 = File-Server (10.21.0.10) — VLAN 21
> - e2/2 = App-Server-Backup (10.20.0.11) — VLAN 20
> - Po2 = uplink to CoreSW1 (ALL cross-zone traffic path 1)
> - Po3 = uplink to CoreSW2 (ALL cross-zone traffic path 2)

---

### SrvSW2

```
conf t
no monitor session 1
monitor session 1 source interface e2/0, e2/1, e2/3, Port-channel2, Port-channel3 both
monitor session 1 destination remote vlan 100
end
```

> **Sources:**
> - e2/0 = Database-Server (10.30.0.10) — VLAN 30
> - e2/1 = File-Server-Backup (10.21.0.11) — VLAN 21
> - e2/3 = DNS-Server (10.20.0.20) — VLAN 20
> - Po2 = uplink to CoreSW2 (ALL cross-zone traffic path 1)
> - Po3 = uplink to CoreSW1 (ALL cross-zone traffic path 2)

---

## Step 3 — RSPAN Destination Session

### SW-Security-Mgmt

```
conf t
no monitor session 1
monitor session 1 source remote vlan 100
monitor session 1 destination interface e0/3
end
```

> Receives RSPAN VLAN 100 traffic from both SrvSW1 and SrvSW2 trunks (e0/0 and e0/1). Delivers mirrored packets to IDS ens4 (e0/3) for nfstream packet capture.

---

## Step 4 — SW-Security-Mgmt Session 2 (Security Management Plane Monitoring)

> **v21 Addition.** Mirrors PA-VM management and IDS management ports into RSPAN VLAN 100.
> Provides the ML model with visibility into the security management plane —
> the highest-value attack target that Session 1 (server zone) does not cover.

### SW-Security-Mgmt

```
conf t
no monitor session 2
monitor session 2 source interface e0/2, e1/0 both
monitor session 2 destination remote vlan 100
end
```

> **Sources:**
> - e0/2 = IDS management (10.40.0.10) — captures all monitoring traffic (syslog, NetFlow, SNMP, Grafana, SSH)
> - e1/0 = PA-VM management (10.40.0.70) — captures firewall admin traffic (GUI, API, SSH, commits)
>
> **Defense value:** Session 1 captures data-plane traffic (server access and cross-zone flows).
> Session 2 captures management-plane traffic (firewall admin and IDS management).
> Together they give the ML model visibility across both planes — an attacker targeting
> the monitoring infrastructure itself is detected by the same ML model they're trying to evade.


---

## RSPAN L2 Path

```
SrvSW1 (e2/0-2 + Po2/Po3)
    │ mirror → RSPAN VLAN 100
    │ trunk e2/3 (allows VLAN 100)
    ▼
SW-Security-Mgmt e0/0 ──────→ e0/3 (access VLAN 100) → IDS ens4
    ▲
    │ trunk e0/1 (allows VLAN 100)
    │
SrvSW2 (e2/0,e2/1,e2/3 + Po2/Po3)
    │ mirror → RSPAN VLAN 100
```

---

## RSPAN Verification

```
! On SrvSW1:
show monitor session 1
! Type: Remote Source Session
! Source Ports: Et2/0, Et2/1, Et2/2, Po2, Po3
! Dest RSPAN VLAN: 100

! On SrvSW2:
show monitor session 1
! Type: Remote Source Session
! Source Ports: Et2/0, Et2/1, Et2/3, Po2, Po3
! Dest RSPAN VLAN: 100

! On SW-Security-Mgmt:
show monitor session 1
! Type: Remote Destination Session
! Source RSPAN VLAN: 100
! Dest Port: Et0/3

! On IDS VM:
ip -s link show ens4 | grep RX -A1
! RX bytes should be growing

# After ~30s of test traffic, confirm flows reach the DB:
curl -s http://localhost:8000/db/stats | python3 -m json.tool
# total_rows should grow; newest_record should be within last minute
# If RSPAN works but predictions stay at 0, check nfstream timeouts (Phase 33.4)

sudo tcpdump -i ens4 -c 20
! Should see mirrored traffic from servers AND building users
```

---

## Multi-Layer Detection Pipeline

```
Layer 1 (RSPAN — packet-level, ~90% coverage):
  SrvSW1/SrvSW2 uplinks + server ports
    → RSPAN VLAN 100 → SW-Sec-Mgmt → IDS ens4
    → nfstream computes 89 CICFlowMeter features
    → POST /predict/batch → XGBoost classification
    → predictions table in nexus_soc.db

Layer 2 (NetFlow — flow-level, 100% coverage):
  All 8 L3 switches (Phase 31)
    → nfcapd on IDS port 2055
    → nfdump CSV export → top-talkers, throughput
    → Grafana dashboards
    → Covers intra-building traffic RSPAN misses

Layer 3 (Syslog — event-level, all 21 switches):
  Phase 30 → rsyslog on IDS port 514
    → per-host log files + Loki/Promtail
    → rule-based alerts (ACL denies, login failures, config changes)

Layer 4 (SNMP — metric-level, 8 L3 switches):
  Phase 29 → Prometheus + SNMP Exporter
    → CPU, memory, interface counters, OSPF/HSRP state
    → threshold alerts in Grafana
```

# Phase 29 — SNMPv3 (All 8 L3 switches)

> **This phase ONLY:** SNMPv3 users, groups, views, traps, ACL.
> Role-based with restricted MIB views per CISA best practice.
>
> **Applied to:** CoreSW1, CoreSW2, DistSW1–4, SrvSW1, SrvSW2.

---

### All 8 L3 Switches

```
conf t
! Remove insecure v1/v2c
no snmp-server community public
no snmp-server community private

! ACL — only IDS server can poll
ip access-list standard ACL-SNMP-ACCESS
 permit 10.40.0.10
 deny any log

! === VIEW-MONITOR (restricted read-only — 13 OID branches) ===
! System info
snmp-server view VIEW-MONITOR 1.3.6.1.2.1.1 included
! Interfaces
snmp-server view VIEW-MONITOR 1.3.6.1.2.1.2 included
! IP statistics
snmp-server view VIEW-MONITOR 1.3.6.1.2.1.4 included
! ICMP statistics
snmp-server view VIEW-MONITOR 1.3.6.1.2.1.5 included
! TCP statistics
snmp-server view VIEW-MONITOR 1.3.6.1.2.1.6 included
! UDP statistics
snmp-server view VIEW-MONITOR 1.3.6.1.2.1.7 included
! SNMP statistics
snmp-server view VIEW-MONITOR 1.3.6.1.2.1.11 included
! IF-MIB (64-bit counters)
snmp-server view VIEW-MONITOR 1.3.6.1.2.1.31 included
! Entity MIB (hardware inventory)
snmp-server view VIEW-MONITOR 1.3.6.1.2.1.47 included
! OSPF MIB
snmp-server view VIEW-MONITOR 1.3.6.1.2.1.14 included
! Cisco CPU
snmp-server view VIEW-MONITOR 1.3.6.1.4.1.9.9.109 included
! Cisco Memory Pool
snmp-server view VIEW-MONITOR 1.3.6.1.4.1.9.9.48 included
! Cisco HSRP MIB
snmp-server view VIEW-MONITOR 1.3.6.1.4.1.9.9.106 included

! === VIEW-CONFIG (full admin access) ===
snmp-server view VIEW-CONFIG iso included

! === GROUPS ===
snmp-server group GRP-MONITOR v3 priv read VIEW-MONITOR access ACL-SNMP-ACCESS
snmp-server group GRP-ADMIN v3 priv read VIEW-CONFIG write VIEW-CONFIG access ACL-SNMP-ACCESS

! === USERS ===
snmp-server user SNMP-MONITOR GRP-MONITOR v3 auth sha Ci$c0@UTCN123 priv aes 128 Ci$c0@UTCN123
snmp-server user SNMP-ADMIN GRP-ADMIN v3 auth sha Ci$c0@UTCN123 priv aes 128 Ci$c0@UTCN123

! === TRAP DESTINATION ===
snmp-server host 10.40.0.10 version 3 priv SNMP-MONITOR

! === TRAPS ===
snmp-server enable traps snmp linkdown linkup coldstart warmstart
snmp-server enable traps ospf state-change
snmp-server enable traps ospf errors
snmp-server enable traps hsrp
snmp-server enable traps syslog
! snmp-server enable traps config — NOT supported on IOL
! snmp-server enable traps cpu threshold — NOT supported on IOL

snmp-server ifindex persist
snmp-server source-interface traps Loopback0
end
```

> **SNMP-MONITOR can see:** system info, interface counters, CPU, memory, OSPF state, HSRP status.
> **SNMP-MONITOR CANNOT see:** running-config, ARP tables, SNMP credentials, routing tables.

---

### SNMPv3 Verification

```
! On IDS VM:
snmpwalk -v3 -u SNMP-MONITOR -l authPriv -a SHA \
  -A 'Ci$c0@UTCN123' -x AES -X 'Ci$c0@UTCN123' \
  10.255.0.7 sysDescr

! On switch:
show snmp user
show snmp group
show snmp view
show snmp host
```

---

# Phase 30 — Syslog (All 21 switches)

> **This phase ONLY:** `logging` commands. All logs sent to IDS server (10.40.0.10).

---

### L3 Switches — CoreSW1, CoreSW2, DistSW1–4, SrvSW1, SrvSW2

> Source: Loopback0

```
conf t
service timestamps log datetime msec localtime
logging host 10.40.0.10
logging trap informational
logging source-interface Loopback0
logging buffered 16384 informational
logging on
logging rate-limit 100
logging origin-id hostname
end
```

---

### AccSW1, AccSW2, AccSW3 — Building 1

> Source: Vlan199

```
conf t
service timestamps log datetime msec localtime
logging host 10.40.0.10
logging trap informational
logging buffered 16384 informational
logging on
logging rate-limit 100
logging origin-id hostname
logging source-interface Vlan199
end
```

---

### AccSW4, AccSW5, AccSW6 — Building 2

> Source: Vlan299

```
conf t
service timestamps log datetime msec localtime
logging host 10.40.0.10
logging trap informational
logging buffered 16384 informational
logging on
logging rate-limit 100
logging origin-id hostname
logging source-interface Vlan299
end
```

---

### AccSW7, AccSW8, AccSW9 — Building 3

> Source: Vlan399

```
conf t
service timestamps log datetime msec localtime
logging host 10.40.0.10
logging trap informational
logging buffered 16384 informational
logging on
logging rate-limit 100
logging origin-id hostname
logging source-interface Vlan399
end
```

---

### AccSW10, AccSW11, AccSW12 — Building 4

> Source: Vlan499

```
conf t
service timestamps log datetime msec localtime
logging host 10.40.0.10
logging trap informational
logging buffered 16384 informational
logging on
logging rate-limit 100
logging origin-id hostname
logging source-interface Vlan499
end
```

---

### SW-Security-Mgmt

> Source: Vlan40

```
conf t
service timestamps log datetime msec localtime
logging host 10.40.0.10
logging trap informational
logging buffered 16384 informational
logging on
logging rate-limit 100
logging origin-id hostname
logging source-interface Vlan40
end
```

---

### Syslog Verification

```
show logging
! Verify: logging host 10.40.0.10, source-interface, origin-id

! Generate a test log line on the switch:
send log "test from $(hostname)"

! On IDS VM:
tail -f /var/log/network/switches.log
```

---

# Phase 31 — Flexible NetFlow (All 8 L3 switches)

> **This phase ONLY:** Flexible NetFlow (FNF) with custom flow record exporting 29 fields.
> Replaces traditional `ip flow-export` with `flow record` / `flow exporter` / `flow monitor`.
>
> **Confirmed working on IOL** — despite initial assumption that FNF wasn't supported.
> The earlier `show flow monitor FNF-MON cache` error was because the monitor didn't exist yet, not because IOL rejected FNF.

---

## Why FNF instead of traditional NetFlow

| | Traditional (`ip flow-export v9`) | Flexible NetFlow (FNF) |
|---|---|---|
| Fields exported | Fixed ~20 fields | **29 custom fields** |
| TCP window size | ❌ | ✅ (maps to model feature #58/#59) |
| TCP header length | ❌ | ✅ |
| IP header length | ❌ | ✅ |
| TTL min/max | ❌ | ✅ |
| IP total length | ❌ | ✅ |
| VLAN ID | ❌ | ✅ (dot1q input) |
| MAC addresses | ❌ | ✅ (src + dst) |
| DSCP | Basic (ToS byte) | ✅ (explicit DSCP) |
| ICMP type/code | ❌ | ✅ |
| Flow direction | ❌ | ✅ |
| Forwarding status | ❌ | ✅ |
| Customizable | ❌ | ✅ |

> **Model impact:** FNF adds TCP window size — this maps directly to feature #58 (Init_Win_bytes_forward), the **#1 most important feature** in the XGBoost model. Traditional NetFlow couldn't provide this.

---

## FNF Feature → ML Model Mapping

| FNF Field | Model Feature # | Importance |
|-----------|----------------|------------|
| transport tcp window-size | #58 Init_Win_bytes_fwd | ⭐ #1 |
| timestamp first/last → duration | #2 Flow Duration | ⭐ #3 |
| counter packets | #3/#4 Tot Fwd/Bwd Pkts | |
| counter bytes | #5/#6 TotLen Fwd/Bwd | |
| → bytes/duration | #15 Flow Bytes/s | ⭐ #10 |
| → packets/duration | #16 Flow Packets/s | ⭐ #8 |
| → duration/(pkts-1) | #17 Flow IAT Mean | ⭐ #6 |
| transport tcp flags | #42-47 Flag Counts | |
| → flag ratios | #70-74, #87 Engineered | |
| ipv4 header-length | #33 Fwd Header Len | ⭐ #7 |
| transport tcp header-length | #61 min_seg_size_fwd | ⭐ #12 |
| ipv4 length total | #37/#38 Min/Max Pkt Len | |
| ipv4 ttl min/max | TTL anomaly detection | |
| datalink dot1q vlan | VLAN/department context | |
| datalink mac src/dst | Device identification | |
| ipv4 dscp | QoS class (voice/video/data) | |
| flow direction | Attack direction indicator | |
| routing forwarding-status | Dropped vs forwarded | |
| transport icmp type/code | ICMP attack classification | |

> **FNF now provides ~35 derivable model features** (up from 25 with traditional NetFlow). Combined with RSPAN's 89/89, this significantly improves the secondary NetFlow model accuracy.

---

## Flow Record (identical on all 8 switches)

```
conf t
flow record NEXUS-RECORD
 description UTCNBOGYOU Maximum Feature Extraction for ML Model
 match ipv4 protocol
 match ipv4 source address
 match ipv4 destination address
 match transport source-port
 match transport destination-port
 match interface input
 match datalink dot1q vlan input
 match datalink mac source address input
 match datalink mac destination address input
 match ipv4 tos
 collect counter bytes long
 collect counter packets long
 collect timestamp absolute first
 collect timestamp absolute last
 collect transport tcp flags
 collect transport tcp window-size
 collect transport tcp header-length
 collect ipv4 dscp
 collect ipv4 header-length
 collect ipv4 ttl minimum
 collect ipv4 ttl maximum
 collect ipv4 length total
 collect ipv4 source mask
 collect ipv4 destination mask
 collect ipv4 id
 collect interface output
 collect routing forwarding-status
 collect flow direction
 collect transport icmp ipv4 type
 collect transport icmp ipv4 code
end
```

## Flow Exporter (identical on all 8 switches)

```
conf t
flow exporter NEXUS-EXPORT
 destination 10.40.0.10
 source Loopback0
 transport udp 2055
 template data timeout 60
 option interface-table
 option exporter-stats
end
```

## Flow Monitor (identical on all 8 switches)

```
conf t
flow monitor NEXUS-MON
 record NEXUS-RECORD
 exporter NEXUS-EXPORT
 cache timeout active 60
 cache timeout inactive 15
end
```

---

## Remove Old Traditional NetFlow (all 8 switches)

> Run this BEFORE applying FNF to interfaces.

```
conf t
no ip flow-export version
no ip flow-export destination 10.40.0.10 2055
no ip flow-export source Loopback0
no ip flow-cache timeout active 1
no ip flow-cache timeout inactive 15
no ip flow-top-talkers
end
```

---

## Apply to Interfaces — CoreSW1, CoreSW2

> 7 port-channels only. No VLAN SVIs on core switches.

```
conf t
interface Port-channel1
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Port-channel2
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Port-channel3
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Port-channel4
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Port-channel5
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Port-channel6
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Port-channel7
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
end
```

## Apply to Interfaces — DistSW1, DistSW2

> 3 port-channels + all B1+B2 VLAN SVIs + management VLANs.

```
conf t
interface Port-channel1
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Port-channel2
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Port-channel3
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan110
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan111
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan112
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan113
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan150
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan151
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan152
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan199
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan210
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan211
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan212
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan213
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan250
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan251
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan252
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan299
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
end
```

## Apply to Interfaces — DistSW3, DistSW4

> 3 port-channels + all B3+B4 VLAN SVIs + management VLANs.

```
conf t
interface Port-channel1
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Port-channel2
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Port-channel3
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan310
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan311
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan312
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan313
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan350
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan351
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan352
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan399
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan410
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan411
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan412
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan413
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan450
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan451
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan452
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan499
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
end
```

## Apply to Interfaces — SrvSW1, SrvSW2

> 3 port-channels + server VLAN SVIs.

```
conf t
interface Port-channel1
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Port-channel2
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Port-channel3
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan20
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan21
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan30
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface Vlan40
 no ip flow ingress
 no ip flow egress
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
end
```

---

## FNF Verification

```
! Flow record — should show 29 fields, 86 bytes
show flow record NEXUS-RECORD

! Flow exporter — destination 10.40.0.10:2055, source Loopback0
show flow exporter NEXUS-EXPORT
show flow exporter NEXUS-EXPORT statistics

! Flow monitor — should show cached flows
show flow monitor NEXUS-MON cache

! Per-interface — confirm monitor attached
show flow interface
```

---

## FNF Fields Exported (29 total, 86 bytes per record)

| # | Field | Type | Use |
|---|-------|------|-----|
| 1 | ipv4 protocol | match | Flow key |
| 2 | ipv4 source address | match | Flow key |
| 3 | ipv4 destination address | match | Flow key |
| 4 | transport source-port | match | Flow key |
| 5 | transport destination-port | match | Flow key |
| 6 | interface input | match | Flow key |
| 7 | datalink dot1q vlan input | match | VLAN/department |
| 8 | datalink mac source address input | match | Device ID |
| 9 | datalink mac destination address input | match | Device ID |
| 10 | ipv4 tos | match | QoS class |
| 11 | counter bytes long | collect | Volume |
| 12 | counter packets long | collect | Volume |
| 13 | timestamp absolute first | collect | Timing |
| 14 | timestamp absolute last | collect | Timing |
| 15 | transport tcp flags | collect | Flag analysis |
| 16 | transport tcp window-size | collect | ⭐ Model #58 |
| 17 | transport tcp header-length | collect | ⭐ Model #61 |
| 18 | ipv4 dscp | collect | QoS |
| 19 | ipv4 header-length | collect | ⭐ Model #33 |
| 20 | ipv4 ttl minimum | collect | TTL analysis |
| 21 | ipv4 ttl maximum | collect | TTL analysis |
| 22 | ipv4 length total | collect | Pkt length |
| 23 | ipv4 source mask | collect | Subnet |
| 24 | ipv4 destination mask | collect | Subnet |
| 25 | ipv4 id | collect | Fragmentation |
| 26 | interface output | collect | Routing path |
| 27 | routing forwarding-status | collect | Drop detection |
| 28 | flow direction | collect | Attack direction |
| 29 | transport icmp ipv4 type+code | collect | ICMP classify |

# Phase 32 — IDS Setup (Ubuntu Desktop — 10.40.0.10)

> Ubuntu Desktop VM on SW-Security-Mgmt with 2 NICs:
> - **ens3** (E0/2) → VLAN 40, 10.40.0.10 — management + syslog/NetFlow/SNMP + internet via the campus network
> - **ens4** (E0/3) → VLAN 100, no IP — RSPAN mirror (promiscuous)
>
> **v21+ UPDATE (2026-06-29):** the direct cloud NIC (`ens5`, 192.168.199.10) was **removed**. The IDS — and the Kali attacker host — now reach the internet **through the campus network** (default route via the Security SVI gateway 10.40.0.252 → IntFW → PA-VM → dual-ISP edge). Their outbound traffic is therefore ordinary, monitored network traffic rather than an out-of-band cloud link, which is also what lets the RSPAN sensor observe Kali's attack traffic end to end.

---

## 32.1 — Network (netplan)

> ⚠ **FIX 2026-05-04**: actual filename is `/etc/netplan/01-ids-network.yaml`, not `01-network.yaml`. Doc-only fix; functionality unchanged.

```yaml
# /etc/netplan/01-ids-network.yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    ens3:
      addresses: [10.40.0.10/24]
      routes:
        - to: default
          via: 10.40.0.252
      nameservers:
        addresses: [10.20.0.20]
        search: [utcnbogyou.local]
    ens4:
      dhcp4: false
      addresses: []
```

```bash
sudo netplan apply
```

> Default route now via **ens3 → 10.40.0.252** (Security SVI gateway on SrvSW1). Both campus (10.0.0.0/8) and internet-bound traffic egress through the campus network (→ IntFW → PA-VM → dual-ISP edge), so the IDS host's own traffic is monitored like any other flow. The former `ens5` cloud NIC (192.168.199.10 → 192.168.199.128) has been removed.
>
> Historical note: pre-2026-05-04 we also had `1-7.0.0.0/8` static routes here as a workaround when switches used public IPs (1.1.1.1…8.8.8.8) as loopbacks. Loopback migration to `10.255.0.0/24` made those routes obsolete — `10.0.0.0/8` now covers them.

---

## 32.2 — Install Packages

```bash
sudo apt update
sudo apt install -y rsyslog snmptrapd snmp snmp-mibs-downloader \
  nfdump tcpdump wireshark tshark net-tools \
  python3-venv python3-pip
```

---

## 32.3 — Rsyslog (UDP+TCP 514)

### Enable UDP/TCP receivers

Uncomment in `/etc/rsyslog.conf`:

```
module(load="imudp")
input(type="imudp" port="514")

module(load="imtcp")
input(type="imtcp" port="514")
```

### Add per-host logging

> ⚠ **FIX 2026-05-04**: previous version of this block was syntactically broken (missing `then {`, dangling `or`). That's why `/etc/rsyslog.d/10-switches.conf` never deployed cleanly and historic switch logs only showed up for one host. Corrected version below.

```bash
sudo tee /etc/rsyslog.d/10-switches.conf << 'EOF'
template(name="PerHostLog" type="string"
  string="/var/log/network/%fromhost-ip%.log")
template(name="SwitchLog" type="string"
  string="%timegenerated% %fromhost-ip% %syslogseverity-text% %msg%\n")

if $fromhost-ip startswith "10." then {
  action(type="omfile" file="/var/log/network/switches.log" template="SwitchLog")
  action(type="omfile" dynaFile="PerHostLog" template="SwitchLog")
  stop
}
EOF

sudo mkdir -p /var/log/network
sudo chown syslog:adm /var/log/network
sudo systemctl restart rsyslog
```

> After loopback migration, per-host files become `/var/log/network/10.255.0.{1..8}.log` automatically — `dynaFile` keys off the source IP each datagram carries, so nothing else needs changing. Old per-IP files (`1.1.1.1.log` etc.) become orphan; safe to delete.

---

## 32.4 — SNMP Trap Receiver (UDP 162)

> ⚠ **FIX 2026-05-04**: original config used `disableAuthorization yes` + `authCommunity public` which only handles **v1/v2c**. Phase 29 sends **v3 priv** traps from `SNMP-MONITOR` — those got silently dropped. Corrected with proper `createUser` directives so v3 priv traps decrypt.

```bash
sudo tee /etc/snmp/snmptrapd.conf << 'EOF'
# v3 priv traps from Phase 29
createUser -e 0x80004fb805 SNMP-MONITOR SHA "Ci$c0@UTCN123" AES "Ci$c0@UTCN123"
authUser log,execute,net SNMP-MONITOR priv

# Also allow v2c for backward compatibility
authCommunity log,execute,net public

[snmp]
logTimestamp 1
EOF

sudo mkdir -p /etc/systemd/system/snmptrapd.service.d
sudo tee /etc/systemd/system/snmptrapd.service.d/override.conf << 'EOF'
[Service]
ExecStart=
ExecStart=/usr/sbin/snmptrapd -f -Lf /var/log/network/snmptraps.log -c /etc/snmp/snmptrapd.conf
EOF

sudo systemctl daemon-reload
sudo systemctl enable snmptrapd
sudo systemctl restart snmptrapd
```

> ⚠ **FIX**: Each Cisco switch has a unique engine ID (derived from MAC). Discover it:
> `show snmp engineID` on each L3 switch.
> Then either use `createUser -e <engineID>` per switch in snmptrapd.conf,
> or remove `-e` entirely to accept any engine ID (less secure but works for lab).

---

## 32.5 — NetFlow Collector (nfcapd — UDP 2055)

> ⚠ **FIX 2026-05-04**: the Debian `nfdump` package ships its own `nfdump@.service` template which auto-starts a `nfdump@default` instance bound to UDP/2055. Our explicit `nfcapd.service` then fails with "Address already in use". Mask the package instance before enabling our own.

```bash
sudo systemctl disable --now nfdump@default.service 2>/dev/null
sudo systemctl mask nfdump@default.service

sudo mkdir -p /var/cache/nfdump
sudo chown nobody:nogroup /var/cache/nfdump

sudo tee /etc/systemd/system/nfcapd.service << 'EOF'
[Unit]
Description=NetFlow Capture Daemon
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/nfcapd -p 2055 -w /var/cache/nfdump
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
# ⚠ PORT 2055 CONFLICT: If Phase 33 (NEXUS) is deployed, nexus-capture
# also binds UDP 2055. Choose ONE:
#   Option A (recommended): Disable nfcapd, let nexus-capture own 2055
#   Option B: Run nfcapd on 2056 (change -p 2055 to -p 2056 above)
# If using Option A:
sudo systemctl disable nfcapd 2>/dev/null
sudo systemctl stop nfcapd 2>/dev/null
sudo systemctl mask nfcapd nfdump@default 2>/dev/null
# If using Option B (keep both):
# sudo systemctl enable nfcapd
# sudo systemctl start nfcapd
```

> Output dir changed to `/var/cache/nfdump` (matches the running config; original doc said `/var/log/netflow`). Pick one and stay consistent.

---

## 32.6 — RSPAN Capture (ens4 promiscuous)

### Promiscuous mode service

```bash
sudo tee /etc/systemd/system/rspan-promisc.service << 'EOF'
[Unit]
Description=Set ens4 promiscuous mode for RSPAN
After=network.target

[Service]
Type=oneshot
ExecStart=/sbin/ip link set ens4 promisc on
ExecStart=/sbin/ip link set ens4 up
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF
```

### Capture service

```bash
sudo mkdir -p /opt/ids/captures

sudo tee /etc/systemd/system/rspan-capture.service << 'EOF'
[Unit]
Description=RSPAN Packet Capture
After=rspan-promisc.service
Requires=rspan-promisc.service

[Service]
Type=simple
ExecStart=/usr/bin/tcpdump -i ens4 -w /opt/ids/captures/rspan_capture.pcap -C 100 -W 10 -Z root
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable rspan-promisc rspan-capture
sudo systemctl start rspan-promisc rspan-capture
```

> `-C 100` = rotate at 100MB, `-W 10` = keep 10 files max (1GB total).

---

## 32.7 — Grafana

```bash
sudo wget -q -O /usr/share/keyrings/grafana.key https://apt.grafana.com/gpg.key
echo "deb [signed-by=/usr/share/keyrings/grafana.key] https://apt.grafana.com stable main" | \
  sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt update
sudo apt install -y grafana
sudo systemctl enable grafana-server
sudo systemctl start grafana-server
```

> Access: http://10.40.0.10:3000 (login: admin / admin — change on first login).

---

## 32.8 — Prometheus + SNMP Exporter

```bash
sudo apt install -y prometheus prometheus-snmp-exporter prometheus-node-exporter
sudo systemctl enable prometheus prometheus-snmp-exporter prometheus-node-exporter
sudo systemctl start prometheus prometheus-snmp-exporter prometheus-node-exporter
```

### snmp_exporter config — `/etc/prometheus/snmp.yml`

> ⚠ **FIX 2026-05-04**: the original snmp.yml had `walk:` entries as MIB symbol names (`sysUpTime`, `interfaces`, `ifXTable`) which snmp_exporter v0.25 does not resolve at runtime — every scrape returned HTTP 500 with `Invalid object identifier`. Also the `interfaces` metric had `oid: 1.3.6.1.2.1.2` (whole subtree) with `indexes: []` (declared scalar) which produced 468 duplicate-collection errors per scrape. Both fixed below.

```bash
sudo tee /etc/prometheus/snmp.yml << 'EOF'
auths:
  utcn_v3:
    version: 3
    username: SNMP-MONITOR
    security_level: authPriv
    auth_protocol: SHA
    password: Ci$c0@UTCN123
    priv_protocol: AES
    priv_password: Ci$c0@UTCN123

modules:
  if_mib:
    walk:
      - 1.3.6.1.2.1.1.3        # sysUpTime
      - 1.3.6.1.2.1.2          # interfaces tree (ifNumber + ifTable)
      - 1.3.6.1.2.1.31.1.1     # ifXTable (high-capacity counters)
    metrics:
      - name: sysUpTime
        oid: 1.3.6.1.2.1.1.3
        type: gauge
        indexes: []
      - name: interfaces
        oid: 1.3.6.1.2.1.2.1   # ifNumber scalar (NOT 1.3.6.1.2.1.2 subtree)
        type: gauge
        indexes: []
      - name: ifIndex
        oid: 1.3.6.1.2.1.2.2.1.1
        type: gauge
        indexes: [{labelname: ifIndex, type: gauge}]
      - name: ifDescr
        oid: 1.3.6.1.2.1.2.2.1.2
        type: DisplayString
        indexes: [{labelname: ifIndex, type: gauge}]
      # ... ifType, ifMtu, ifSpeed, ifAdminStatus, ifOperStatus,
      #     ifInOctets, ifOutOctets, ifInErrors, ifOutErrors,
      #     ifInDiscards, ifOutDiscards, ifHCInOctets, ifHCOutOctets, etc.
      # Generate the rest with `snmp_exporter generator`:
      #   github.com/prometheus/snmp_exporter/tree/main/generator
EOF

sudo systemctl restart prometheus-snmp-exporter
```

### Prometheus config — add SNMP scrape targets

> ⚠ **FIX 2026-05-04**: original block referenced `auth: [public_v2]` which doesn't match Phase 29's SNMPv3 config. Use `auth: [utcn_v3]`.

Add to `/etc/prometheus/prometheus.yml` under `scrape_configs:`:

```yaml
  - job_name: 'snmp'
    scrape_interval: 60s
    scrape_timeout: 30s
    static_configs:
      - targets:
        - 10.255.0.1    # CoreSW1
        - 10.255.0.2    # CoreSW2
        - 10.255.0.3    # DistSW1
        - 10.255.0.4    # DistSW2
        - 10.255.0.5    # DistSW3
        - 10.255.0.6    # DistSW4
        - 10.255.0.7    # SrvSW1
        - 10.255.0.8    # SrvSW2
    metrics_path: /snmp
    params:
      module: [if_mib]
      auth: [utcn_v3]
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:9116
```

> **CRITICAL:** Indent `- job_name: 'snmp'` with 2 spaces to align under `scrape_configs`.
>
> **TSDB clock-skew note (2026-05-04):** if Prometheus's TSDB head block anchors to a future timestamp (host clock jumped forward at boot, NTP corrected backward), every new sample is rejected with `Error on ingesting samples that are too old or are too far into the future`. Recovery: wait for the head block to roll (max 2h) or `systemctl stop prometheus && rm -rf /var/lib/prometheus/metrics2/* && systemctl start prometheus`.

```bash
sudo systemctl restart prometheus
```

---

## 32.9 — Loki + Promtail (Syslog Visualization in Grafana)

### Install Loki + Promtail

```bash
cd /tmp
wget https://github.com/grafana/loki/releases/download/v2.9.4/loki-linux-amd64.zip
wget https://github.com/grafana/loki/releases/download/v2.9.4/promtail-linux-amd64.zip
unzip loki-linux-amd64.zip
unzip promtail-linux-amd64.zip
sudo mv loki-linux-amd64 /usr/local/bin/loki
sudo mv promtail-linux-amd64 /usr/local/bin/promtail
sudo chmod +x /usr/local/bin/loki /usr/local/bin/promtail
```

### Loki config

```bash
sudo mkdir -p /etc/loki /var/lib/loki

sudo tee /etc/loki/loki-config.yaml << 'EOF'
auth_enabled: false
server:
  http_listen_port: 3100
common:
  path_prefix: /var/lib/loki
  storage:
    filesystem:
      chunks_directory: /var/lib/loki/chunks
      rules_directory: /var/lib/loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory
schema_config:
  configs:
    - from: 2020-10-24
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h
EOF
```

### Promtail config

```bash
sudo mkdir -p /etc/promtail

sudo tee /etc/promtail/promtail-config.yaml << 'EOF'
server:
  http_listen_port: 9080
  grpc_listen_port: 0
positions:
  filename: /tmp/positions.yaml
clients:
  - url: http://localhost:3100/loki/api/v1/push
scrape_configs:
  - job_name: switch-syslogs
    static_configs:
      - targets:
          - localhost
        labels:
          job: switch-syslogs
          __path__: /var/log/network/*.log
    pipeline_stages:
      - regex:
          expression: '^\S+ (?P<source_ip>\S+) (?P<severity>\S+) (?P<hostname>\S+):'
      - labels:
          source_ip:
          severity:
          hostname:
EOF
```

> In Grafana Explore → Loki, filter by: `{job="switch-syslogs", source_ip="10.255.0.7"}` or `{hostname="SrvSW1"}`

### Systemd services

```bash
# Loki
sudo tee /etc/systemd/system/loki.service << 'EOF'
[Unit]
Description=Loki Log Aggregation
After=network.target
[Service]
Type=simple
User=nobody
ExecStart=/usr/local/bin/loki -config.file=/etc/loki/loki-config.yaml
Restart=on-failure
[Install]
WantedBy=multi-user.target
EOF

# Promtail
sudo tee /etc/systemd/system/promtail.service << 'EOF'
[Unit]
Description=Promtail Log Collector
After=network.target loki.service
[Service]
Type=simple
ExecStart=/usr/local/bin/promtail -config.file=/etc/promtail/promtail-config.yaml
Restart=on-failure
[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable loki promtail
sudo systemctl start loki promtail
```

---

## 32.10 — Grafana Dashboard Setup

1. **Add Prometheus data source:** Settings → Data Sources → Prometheus → URL: `http://localhost:9090` → Save & Test
2. **Add Loki data source:** Settings → Data Sources → Loki → URL: `http://localhost:3100` → Save & Test

> ⚠ **FIX 2026-05-04**: dashboard ID 9908 (the community Cisco SNMP dashboard) expects metrics like `dot1dStpPortState` that are NOT in the if_mib module of Phase 32.8's snmp.yml. Importing it gives all-blank panels. Build a custom dashboard instead — the metrics actually emitted are: `up`, `sysUpTime`, `ifAdminStatus`, `ifOperStatus`, `ifIndex`, `ifDescr`, `ifInOctets`, `ifOutOctets`, `ifInErrors`, `ifOutErrors`, `ifInDiscards`, `ifOutDiscards`, `ifHCInOctets`, `ifHCOutOctets`, `ifSpeed`, `ifHighSpeed`, plus `interfaces` (scalar count).

3. **Build a working SNMP dashboard from scratch** — see `~/Desktop/dashboard_build.py` from the 2026-05-04 session, which POSTs a complete dashboard via the Grafana HTTP API. Key points:
   - Filter every query with `instance=~"10\\.255\\..+"` to avoid matching stale series from before the loopback migration.
   - Use `rate(metric[5m])` not `[1m]` — scrape interval is 60s and `rate()` needs ≥2 samples in the window.

---

## 32.11 — Verify All Services

```bash
echo "GRAFANA:        $(sudo systemctl is-active grafana-server)"
echo "PROMETHEUS:     $(sudo systemctl is-active prometheus)"
echo "SNMP-EXPORTER:  $(sudo systemctl is-active prometheus-snmp-exporter)"
echo "NODE-EXPORTER:  $(sudo systemctl is-active prometheus-node-exporter)"
echo "LOKI:           $(sudo systemctl is-active loki)"
echo "PROMTAIL:       $(sudo systemctl is-active promtail)"
echo "RSYSLOG:        $(sudo systemctl is-active rsyslog)"
echo "SNMPTRAPD:      $(sudo systemctl is-active snmptrapd)"
echo "NFCAPD:         $(sudo systemctl is-active nfcapd)"
echo "RSPAN-PROMISC:  $(sudo systemctl is-active rspan-promisc)"
echo "RSPAN-CAPTURE:  $(sudo systemctl is-active rspan-capture)"
echo "NEXUS-API:      $(sudo systemctl is-active nexus-api)"
echo "NEXUS-CAPTURE:  $(sudo systemctl is-active nexus-capture)"
```

> All should show `active`. If `nexus-api` / `nexus-capture` show `inactive` or are missing, see Phase 33.

---

# Phase 33 — NEXUS Application Stack

> **Added 2026-05-04.** The IDS app layer that consumes the data plumbed in Phases 28–32.
>
> - **nexus-api** — FastAPI server on `:8000`. Hosts the hierarchical 11-class XGBoost ensemble at `/predict` and `/predict/batch`. 89 features, 98.7% F1, 0.18% FAR. Endpoints: `/predict`, `/predict/batch`, `/upload/csv`, `/predictions`, `/predictions/stats`, `/health`, `/classes`, `/features`, `/data/sample`, `/db/stats`.
> - **nexus-capture** — flow_capture.py listening on `:514`, `:162`, `:2055`. Uses nfstream to extract 89 NetFlow features per flow, batches them, calls `/predict/batch`, writes results to `nexus_soc.db` (SQLite).
> - **nexus-frontend** — Vite + React UI on `:3001` (Vite picks 3001 because Grafana owns 3000). Talks to FastAPI for live alerts, prediction history, and the geomap.

---

## 33.1 — Layout

```
/home/bogdan/Downloads/nexus-deploy-master/
├── api.py                    # FastAPI entry
├── model.py                  # ensemble loader
├── ws.py                     # WebSocket /live-logs
├── deps.py                   # DI: model, db
├── db.py                     # SQLite predictions table
├── schemas.py                # Pydantic
├── routes/                   # endpoint modules
├── capture/                  # flow_capture + sources/
│   ├── flow_capture.py
│   ├── sources/{netflow,syslog,snmp,nfstream}_source.py
│   └── config.py             # ports + SWITCH_VLAN_MAP
├── data_utils/               # constants.py, features.py, loading.py
├── models/                   # serialized XGBoost / LightGBM / CatBoost ensemble
├── nexus-frontend/           # Vite + React
└── nexus_soc.db              # predictions store
```

---

## 33.2 — Python venv + dependencies

```bash
cd /home/bogdan/Downloads/nexus-deploy-master
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.lock
deactivate
```

---

## 33.3 — Systemd: nexus-api

```bash
sudo tee /etc/systemd/system/nexus-api.service << 'EOF'
[Unit]
Description=NEXUS SOC FastAPI (XGBoost IDS)
After=network.target
Wants=network-online.target

[Service]
Type=simple
User=bogdan
WorkingDirectory=/home/bogdan/Downloads/nexus-deploy-master
ExecStart=/home/bogdan/Downloads/nexus-deploy-master/.venv/bin/python -m uvicorn api:app --host 0.0.0.0 --port 8000
Restart=on-failure
Environment=PYTHONUNBUFFERED=1

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now nexus-api
```

---

## 33.4 — Systemd: nexus-capture

```bash
sudo tee /etc/systemd/system/nexus-capture.service << 'EOF'
[Unit]
Description=NEXUS capture (RSPAN+NetFlow+Syslog+SNMP -> /predict/batch)
After=network.target nexus-api.service
Conflicts=nfcapd.service nfdump@default.service
Wants=nexus-api.service

[Service]
Type=simple
User=root
WorkingDirectory=/home/bogdan/Downloads/nexus-deploy-master
ExecStart=/home/bogdan/Downloads/nexus-deploy-master/.venv/bin/python /home/bogdan/Downloads/nexus-deploy-master/capture/flow_capture.py
Restart=on-failure
Environment=PYTHONUNBUFFERED=1
Environment=CAPTURE_IFACE=ens4

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now nexus-capture
```

> Runs as root because it binds privileged ports 514 and 162. nfstream sniffing on `ens4` also requires CAP_NET_RAW.
>
> ⚠ **FIX**: nfstream timeouts must be tuned for live monitoring:
> `idle_timeout=15, active_timeout=30` in `capture/sources/nfstream_source.py`.
> Defaults (120s/1800s) make continuous attacks invisible — the DB sat at 41 rows for 17 hours until this was fixed.
>
> ⚠ **Note**: Both tcpdump (Phase 32.6) and nfstream (Phase 33.4) read from ens4 simultaneously.
> This works because both attach via AF_PACKET — the kernel fans out packets to each socket. Neither steals frames from the other.

---

## 33.5 — Frontend (Vite dev or built)

### Dev mode

```bash
cd /home/bogdan/Downloads/nexus-deploy-master/nexus-frontend
npm install
npm run dev -- --host 0.0.0.0
# → http://localhost:5173/  (Vite default)
# To pin port 3001: npm run dev -- --host 0.0.0.0 --port 3001
```

### Production build behind nginx

```bash
cd /home/bogdan/Downloads/nexus-deploy-master/nexus-frontend
npm run build
# Output: ./dist/
sudo cp -r dist/* /var/www/nexus/
```

```nginx
# /etc/nginx/sites-available/nexus
server {
  listen 8081 default_server;
  server_name _;
  root /var/www/nexus;
  index index.html;
  location / { try_files $uri /index.html; }
  location /api/ {
    proxy_pass http://127.0.0.1:8000/;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }
  location /ws/ {
    proxy_pass http://127.0.0.1:8000/ws/;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
  }
}
```

```bash
sudo ln -sf /etc/nginx/sites-available/nexus /etc/nginx/sites-enabled/nexus
sudo nginx -t && sudo systemctl reload nginx
```

---

## 33.6 — Verification

```bash
# Model alive?
curl -s http://localhost:8000/health | python3 -m json.tool

# Capture pipeline writing predictions?
sqlite3 /home/bogdan/Downloads/nexus-deploy-master/nexus_soc.db \
  "SELECT created_at, attack_type, severity, confidence, src_ip, dst_ip, dst_port\
  FROM predictions ORDER BY rowid DESC LIMIT 20;"

# Live-log WebSocket?
curl -i --no-buffer \
  -H "Connection: Upgrade" -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: dGVzdA==" \
  http://localhost:8000/ws/live-logs

# Manual one-shot prediction:
curl -s http://localhost:8000/data/sample > /tmp/s.json
curl -s -X POST http://localhost:8000/predict \
  -H 'Content-Type: application/json' \
  -d @/tmp/s.json | python3 -m json.tool
```

---

## Web Access URLs

| Service | URL | Port |
|---------|-----|------|
| Grafana | http://10.40.0.10:3000 | 3000 |
| Frontend (Vite dev) | http://10.40.0.10:5173 | 5173 |
| Frontend (nginx prod) | http://10.40.0.10:8081 | 8081 |
| FastAPI / NEXUS API | http://10.40.0.10:8000 | 8000 |
| Prometheus | http://10.40.0.10:9090 | 9090 |
| SNMP Exporter | http://10.40.0.10:9116 | 9116 |
| Node Exporter | http://10.40.0.10:9100 | 9100 |
| Loki | http://10.40.0.10:3100 | 3100 |

---

## Bug-Fix Index (2026-05-04)



| Phase | Bug | Fix |

|-------|-----|-----|

| 32.5 / 33.4 | nfcapd and nexus-capture both bind UDP 2055 → EADDRINUSE | Drop nfcapd (Option A); or Conflicts= + split ports |

| 33.4 | nfstream defaults (120s/1800s) hide live attacks until idle | idle_timeout=15, active_timeout=30 in nfstream_source.py |

| 33.4 | Requires=nexus-api.service kills capture on API crash | Changed to Wants= |

| 33.5 | Doc says Vite=3001 but actual default=5173 | Updated URL to 5173 |

| 33.6 | SQL columns predicted_class / source_ip don't exist | Replaced with attack_type, src_ip |

| 32.4 | engineID is host-specific, hardcoded -e breaks other switches | Document show snmp engineID discovery flow |

| 32.6 / 33.4 | Unclear if tcpdump and nfstream conflict on ens4 | Added AF_PACKET note — both work side-by-side |

| 28 | RSPAN works but predictions=0 (nfstream timeout) | Added DB verification step after tcpdump check |



---

## Log Locations

| Log | Path |
|-----|------|
| All switch syslog | /var/log/network/switches.log |
| Per-switch syslog | /var/log/network/\<IP\>.log |
| SNMP traps | /var/log/network/snmptraps.log |
| NetFlow data | /var/cache/nfdump/ |
| RSPAN captures | /opt/ids/captures/ |
| FastAPI predictions | nexus_soc.db (SQLite, predictions table) |

---

## Analysis Commands

```bash
# Live syslog
tail -f /var/log/network/switches.log

# Live SNMP traps
tail -f /var/log/network/snmptraps.log

# Top talkers (NetFlow)
nfdump -R /var/cache/nfdump/ -s srcip -n 10

# RSPAN in Wireshark
wireshark /opt/ids/captures/rspan_capture.pcap

# SNMP poll a switch manually
snmpwalk -v3 -u SNMP-MONITOR -l authPriv -a SHA \
  -A 'Ci$c0@UTCN123' -x AES -X 'Ci$c0@UTCN123' \
  10.255.0.7 sysDescr

# Check per-switch syslog
ls -la /var/log/network/
# Files named by source IP: 10.255.0.1.log, 10.99.1.11.log, etc.

# Last N predictions from the model
sqlite3 /home/bogdan/Downloads/nexus-deploy-master/nexus_soc.db \
  "SELECT created_at, predicted_class, confidence, source_ip, dst_port FROM predictions ORDER BY rowid DESC LIMIT 20;"
```

---

## Phase Summary

| Phase | What | Applied To |
|-------|------|------------|
| 28 | RSPAN sessions + RSPAN VLAN | SrvSW1, SrvSW2, SW-Security-Mgmt + transit |
| 29 | SNMPv3 (views, groups, users, traps) | All 8 L3 switches |
| 30 | Syslog (per-building source interface) | All 21 switches |
| 31 | NetFlow v9 export | All 8 L3 switches |
| 32 | IDS Ubuntu base (rsyslog, snmptrapd, nfcapd, RSPAN, Grafana, Prometheus, Loki) | IDS VM 10.40.0.10 |
| 33 | NEXUS application stack (FastAPI, capture, frontend) | IDS VM 10.40.0.10 |

---

## 2026-05-04 Bug-fix Index

Quick lookup for the corrections in this revision:

| Section | Was | Now |
|---|---|---|
| 32.1 | filename `01-network.yaml` | `01-ids-network.yaml` |
| 32.3 | `if ($fromhost-ip startswith "10." or` (broken) | `if $fromhost-ip startswith "10." then {` |
| 32.4 | only v2c authCommunity, dropped v3 priv traps silently | added `createUser` + `authUser SNMP-MONITOR priv` |
| 32.5 | port collision with package's `nfdump@default.service` | mask the package instance first |
| 32.5 | output dir `/var/log/netflow` | `/var/cache/nfdump` (matches running config) |
| 32.8 | `walk: [sysUpTime, interfaces, ifXTable]` (symbolic, snmp_exporter rejects) | numeric OIDs |
| 32.8 | `interfaces` metric `oid: 1.3.6.1.2.1.2` (subtree) with `indexes: []` (468 dup errors) | `oid: 1.3.6.1.2.1.2.1` (ifNumber scalar) |
| 32.8 | `auth: [public_v2]` | `auth: [utcn_v3]` |
| 32.10 | "Import dashboard 9908" | dashboard 9908 needs metrics not in if_mib module — build custom |
| 32.11 | 9-service list | added node_exporter, rspan-promisc, nexus-api, nexus-capture |

---

## Known IOL Limitations (Monitoring-related)

| Issue | Workaround |
|-------|------------|
| RSPAN doesn't work across L3 port-channels | Use NetFlow for building traffic |
| `snmp-server enable traps config` not supported on IOL | Use syslog for config change alerts |
| `snmp-server enable traps cpu threshold` not supported on IOL | Use Prometheus node exporter instead |
| IOL clocks drift faster than real hardware | `clock read-calendar` to reset |
| Public IPs as switch loopbacks (1.1.1.1…) silently NAT to internet | Migrate to RFC1918 (`10.255.0.0/24`) — completed 2026-05-04 |

---

*HORUS — UTCNBOGYOU Enterprise Network — Section F: Monitoring & IDS*
*Phases 28–33 · Each phase contains ONLY its own commands*
*v15 — original May 2026, revised 2026-05-04 (loopback migration + bug fixes)*
