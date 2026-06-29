# HORUS Project — UTCNBOGYOU Enterprise Network
> *An AI-Powered Enterprise Network Architecture with Protocol-Level Micro-Segmentation and XGBoost-Based Intrusion Detection*

---

# Section G4 — Cisco FTDv + OSPF Integration + Management Plane

> **Phases 38-40 — Internal Firewall (IPS/AMP), OSPF to Core, DNS/Syslog/SNMP/NetFlow Integration**

---

# Phase 38 — Cisco FTDv (Internal Firewall + IPS)

> **v19 UPDATE — FTDv Reconfigured:**
> - Factory reset and reconfigured via FDM GUI
> - Interfaces: outside (192.168.100.2), pa-link (10.0.103.2), inside-1 (10.0.200.1), inside2 (10.0.201.5)
> - Static routes: default via PA-VM (192.168.100.1), campus via CoreSW1 (10.0.200.2) and CoreSW2 (10.0.201.6)
> - ACPs: Allow-Outside-to-Inside, Allow-Inside-to-Outside, connection logging to 10.40.0.10:514
> - OSPF: FlexConfig network statements for area 0 (10.0.200.0/30 + 10.0.201.4/30)
> - OSPF Interface Settings: MD5 auth key-id 1, point-to-point on inside-1 and inside2
> - NSEL NetFlow: FlexConfig flow-export to 10.40.0.10:2055
> - IPS: Requires Threat license (not available in lab)
> - CoreSW1/CoreSW2: Static default routes to FTDv + IP SLA tracking
> - Area 0 authentication message-digest on CoreSW1/CoreSW2


> **This phase ONLY:** FTDv interfaces, zones, access control policies, IPS.

## 38.1 — Interfaces

| Interface | Zone | IP | Purpose |
|-----------|------|----|---------|
| GigE 0/0 | OUTSIDE | 192.168.100.2/24 | DMZ-facing |
| GigE 0/1 | INSIDE-1 | 10.0.200.1/30 | CoreSW1-facing |
| GigE 0/2 | INSIDE-2 | 10.0.201.5/30 | CoreSW2-facing |
| Management | MGMT | 10.40.0.71/24 | Management VLAN 40 |

## 38.2 — Access Control Policies

| # | Rule | Source | Destination | Action | IPS Policy |
|---|------|--------|-------------|--------|------------|
| 1 | DMZ-to-AppServers | 192.168.100.0/24 | 10.20.0.0/24 | Allow | Balanced |
| 2 | DMZ-to-FileServers | 192.168.100.0/24 | 10.21.0.0/24 | Allow | Balanced |
| 3 | DMZ-to-Inside-Block | 192.168.100.0/24 | 10.0.0.0/8 | Block | N/A |
| 4 | Inside-to-DMZ | 10.0.0.0/8 | 192.168.100.0/24 | Allow | Balanced |
| 5 | Inside-to-Internet | 10.0.0.0/8 | Any | Allow | Connectivity |
| 6 | Default-Block | Any | Any | Block | N/A |

## 38.3 — IPS Configuration

- **Snort 3 Engine** — balanced security/performance profile
- **AMP (Advanced Malware Protection)** — file inspection + cloud lookup
- **Network Discovery** — auto-detect hosts and applications
- **File Policy** — block executables from DMZ, inspect archives

## 38.4 — FTDv OSPF

> **Must match campus OSPF parameters:** reference-bandwidth 10000, MD5 auth,
> passive-interface default, SPF/LSA timers. Inconsistency causes cost
> mismatches and adjacency failures.

```
router ospf 1
 router-id 10.255.0.9
 auto-cost reference-bandwidth 10000
 timers throttle spf 50 200 5000
 timers throttle lsa 0 200 5000
 log-adjacency-changes detail
 area 0 authentication message-digest
 passive-interface default
 no passive-interface GigabitEthernet0/1
 no passive-interface GigabitEthernet0/2
 network 10.0.200.0 0.0.0.3 area 0
 network 10.0.201.0 0.0.0.3 area 0
 redistribute static subnets
 default-information originate always

interface GigabitEthernet0/1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point

interface GigabitEthernet0/2
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
```

> **OSPF Consistency Checklist — FTDv vs Campus:**
>
> | Parameter | Campus (Section B) | FTDv (Section G) | Match? |
> |-----------|-------------------|-----------------|--------|
> | Reference BW | 10000 | 10000 | ✅ |
> | MD5 Auth | area 0 message-digest | area 0 message-digest | ✅ |
> | MD5 Key | key 1 md5 Ci$c0@UTCN123 | key 1 md5 Ci$c0@UTCN123 | ✅ |
> | Passive default | Yes | Yes | ✅ |
> | Network type | point-to-point | point-to-point | ✅ |
> | SPF timers | 50/200/5000 | 50/200/5000 | ✅ |
> | LSA timers | 0/200/5000 | 0/200/5000 | ✅ |
> | Log adjacency | detail | detail | ✅ |
>
> **Default route flow:**
> ```
> ISP-1/2 → Edge-R1/R2 (BGP default 0.0.0.0/0)
>    → PA-VM (static default to Edge)
>    → FTDv (static default to PA-VM)
>    → OSPF default-information originate always
>    → CoreSW1/CoreSW2 learn 0.0.0.0/0 as O*E2
>    → DistSW1-4 learn via totally stubby default (O*IA)
>    → All campus devices have internet path
> ```

---


## 38.5 — FTDv Connection Event Logging

> Log ALL connections through FTDv to IDS for ML model correlation.
> Every flow creates a log entry — the ML model uses these for feature extraction.

```
! FTDv Connection Event Logging (via FDM CLI):
! Policies > Access Control > Logging tab:
!   Log at Beginning of Connection: Yes
!   Log at End of Connection: Yes
!   Send Connection Events to: 10.40.0.10 (IDS)
!   Syslog Severity: Informational
!
! For each rule in the ACP:
!   Edit rule > Logging > Log at Beginning and End
!   Syslog Server: 10.40.0.10
```

## 38.6 — FTDv File Policy (Detailed)

> Block dangerous file types from DMZ to Inside. Inspect archives.

```
! File Policy: BLOCK-MALWARE (via FDM):
! Policies > Access Control > File Policy:
!
! Rule 1: Block executables from DMZ
!   Application Protocol: Any
!   Action: Block
!   File Types: EXE, DLL, BAT, PS1, SH, VBS, WSF, SCR, PIF, COM
!   Direction: DMZ to Inside
!
! Rule 2: Inspect archives
!   Application Protocol: Any
!   Action: Malware Cloud Lookup
!   File Types: ZIP, RAR, 7Z, TAR, GZ
!   Direction: Any
!
! Rule 3: Block from outside
!   Action: Block
!   File Types: EXE, DLL, BAT, PS1, SH, JAR, MSI
!   Direction: Outside to Inside
!
! Apply to ACP rules 1, 2, 4, 5 (all Allow rules)
```

## 38.7 — FTDv NSEL (NetFlow Security Event Logging)

```
! FTDv NSEL (via FlexConfig):
! flow-export event-type all destination 10.40.0.10 2055
!
! Events exported:
!   - flow-create: new connection established
!   - flow-teardown: connection closed
!   - flow-denied: connection blocked by ACP
!   - flow-update: long-lived connections (every 60s)
!
! IDS receives these as NetFlow v9 records with security context
! (rule name, action, user, application) — enriches ML model features
```
# Phase 39 — OSPF Integration (FTDv to Core)

> **This phase ONLY:** New interfaces + OSPF adjacency on CoreSW1 and CoreSW2 to FTDv.

### CoreSW1 — New interface to FTDv

```
conf t
interface e3/x
 description FTDv-INSIDE-1
 no switchport
 ip address 10.0.200.2 255.255.255.252
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
router ospf 1
 no passive-interface e3/x
end
```

### CoreSW2 — New interface to FTDv

```
conf t
interface e3/x
 description FTDv-INSIDE-2
 no switchport
 ip address 10.0.201.6 255.255.255.252
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Ci$c0@UTCN123
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
router ospf 1
 no passive-interface e3/x
end
```

### CoreSW1 — IP SLA Tracking FTDv

```
conf t
ip sla 2
 icmp-echo 10.0.200.1 source-interface e3/x
 frequency 5
ip sla schedule 2 life forever start-time now
track 2 ip sla 2 reachability

! Default route via FTDv — removed if FTDv goes down
ip route 0.0.0.0 0.0.0.0 10.0.200.1 track 2
end
```

### CoreSW2 — IP SLA Tracking FTDv

```
conf t
ip sla 2
 icmp-echo 10.0.201.5 source-interface e3/x
 frequency 5
ip sla schedule 2 life forever start-time now
track 2 ip sla 2 reachability

ip route 0.0.0.0 0.0.0.0 10.0.201.5 track 2
end
```

> **Why IP SLA on CoreSW?** The FTDv advertises the default route via OSPF
> (`default-information originate`). If FTDv crashes, OSPF withdraws the route
> automatically. But if FTDv is up but the link to PA-VM is down, FTDv still
> advertises the default into a black hole. IP SLA catches this by pinging
> FTDv directly — if it fails, the tracked static route is removed.

### OSPF Verification

```
show ip ospf neighbor
show ip route ospf
show ip ospf interface brief
```

---

# Phase 40 — Management Plane + DNS + Monitoring

> **This phase ONLY:** Firewall MGMT ports on SW-Security-Mgmt, DNS records, monitoring integration.

## 40.1 — SW-Security-Mgmt Port Updates

```
conf t
interface e1/0
 description PA-VM-MGMT_10.40.0.70
 switchport access vlan 40
 switchport mode access
 no cdp enable
 spanning-tree portfast edge
 spanning-tree bpduguard enable
 no shutdown
interface e1/1
 description FTDv-MGMT_10.40.0.71
 switchport access vlan 40
 switchport mode access
 no cdp enable
 spanning-tree portfast edge
 spanning-tree bpduguard enable
 no shutdown
end
```

## 40.2 — DNS Records

```bash
cat >> /etc/dnsmasq.conf << 'EOF'
address=/paloalto.utcnbogyou.local/10.40.0.70
address=/firepower.utcnbogyou.local/10.40.0.71
address=/webserver.utcnbogyou.local/192.168.100.10
address=/mailgw.utcnbogyou.local/192.168.100.20
# address=/vpn.utcnbogyou.local/192.168.100.30  # REMOVED - VPN on PA-VM
address=/honeypot.utcnbogyou.local/192.168.100.50
address=/dmzlog.utcnbogyou.local/192.168.100.60
address=/edge-r1.utcnbogyou.local/10.0.100.1
address=/edge-r2.utcnbogyou.local/10.0.100.2
EOF
rc-service dnsmasq restart
```

## 40.3 — Syslog from Firewalls

```
! PA-VM syslog (Web GUI: Device > Syslog):
set shared log-settings syslog DMZ-Syslog server DMZ-Log-Collector server 192.168.100.60
set shared log-settings syslog DMZ-Syslog server DMZ-Log-Collector transport UDP
set shared log-settings syslog DMZ-Syslog server DMZ-Log-Collector port 514
set shared log-settings syslog DMZ-Syslog server DMZ-Log-Collector facility LOG_USER
```

## 40.4 — SNMP from Firewalls

```
! PA-VM SNMP
set deviceconfig system snmp-setting access-setting version v3
set deviceconfig system snmp-setting access-setting version v3 views VIEW-ALL oid 1.3.6.1 option include
set deviceconfig system snmp-setting access-setting version v3 users SNMP-MONITOR authpwd Ci$c0@UTCN123 privpwd Ci$c0@UTCN123 authtype sha privtype aes
```

## 40.5 — NetFlow from Edge Routers

```
conf t
ip flow-export version 9
ip flow-export destination 10.40.0.10 2055
ip flow-export source e0/1
interface e0/0
 ip flow ingress
 ip flow egress
interface e0/2
 ip flow ingress
 ip flow egress
end
```

---


---


---


## 40.6 — Prometheus Targets for DMZ + Firewalls

> Add DMZ node_exporters and firewall SNMP targets to Prometheus on IDS (10.40.0.10).

```yaml
# Add to /etc/prometheus/prometheus.yml on IDS:

  # DMZ Server Metrics (node_exporter)
  - job_name: "dmz-servers"
    scrape_interval: 30s
    static_configs:
      - targets:
        - "192.168.100.10:9100"  # Web Server
        - "192.168.100.20:9100"  # Mail Gateway
        - "192.168.100.30:9100"  # VPN Server
        - "192.168.100.60:9100"  # Log Collector
        labels:
          zone: "dmz"

  # Firewall SNMP Metrics
  - job_name: "firewalls"
    scrape_interval: 60s
    static_configs:
      - targets:
        - "10.40.0.70"   # PA-VM
        - "10.40.0.71"   # FTDv
    metrics_path: /snmp
    params:
      module: [if_mib]
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - target_label: __address__
        replacement: 127.0.0.1:9116  # SNMP Exporter

  # Edge Router SNMP
  - job_name: "edge-routers"
    scrape_interval: 60s
    static_configs:
      - targets:
        - "10.0.100.1"   # Edge-R1
        - "10.0.100.2"   # Edge-R2
    metrics_path: /snmp
    params:
      module: [if_mib]
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - target_label: __address__
        replacement: 127.0.0.1:9116
```

```bash
# Restart Prometheus
systemctl restart prometheus
```

## 40.7 — Grafana DMZ Dashboard

> Create a dedicated Grafana dashboard for DMZ zone monitoring.
> Import via Grafana Web GUI (http://10.40.0.10:3000) > Dashboards > Import.

> **Dashboard panels:**
>
> | Panel | Data Source | Query |
> |-------|-----------|-------|
> | DMZ Server CPU/RAM/Disk | Prometheus | node_cpu, node_memory, node_filesystem |
> | Web Server requests/sec | Prometheus | nginx_http_requests_total |
> | Mail Gateway queue length | Prometheus | postfix_queue_length |
> | WireGuard active peers | Prometheus | wireguard_peers |
> | PA-VM throughput (in/out) | Prometheus (SNMP) | ifHCInOctets, ifHCOutOctets |
> | FTDv blocked connections | Loki (syslog) | count_over_time({job="ftdv"} |
> | Honeypot alerts | Loki (syslog) | {job="honeypot"} |= "HONEYPOT ALERT" |
> | BGP peer status | Prometheus (SNMP) | bgpPeerState |
> | VPN tunnel status | Prometheus | wireguard_latest_handshake |
> | Top blocked source IPs | Loki | topk(10, count_over_time({job="paloalto"} |= "deny")) |

## 40.8 — Syslog Correlation (PA-VM + FTDv + Campus + Honeypot)

> All syslog sources converge on IDS (10.40.0.10). Promtail ingests into Loki.
> Grafana queries correlate across sources.

> **Correlation rules:**
>
> | Pattern | Sources | Action |
> |---------|---------|--------|
> | Same src IP blocked by PA-VM AND flagged by ML model | PA-VM syslog + NEXUS predictions | High confidence alert |
> | Src IP hits honeypot THEN probes real server | Honeypot syslog + RSPAN/FNF | Attack progression detected |
> | FTDv denies connection from DMZ to Inside | FTDv syslog | Compromised DMZ server alert |
> | Multiple failed SSH from same IP across servers | Campus syslog + DMZ syslog | Brute-force campaign |
> | BGP peer down + increased external traffic | Edge SNMP + PA-VM syslog | Possible DDoS during failover |
## Management Access Summary

| Device | MGMT IP | Access Method | URL |
|--------|---------|--------------|-----|
| PA-VM | 10.40.0.70 | Web GUI | https://10.40.0.70 |
| FTDv | 10.40.0.71 | FDM / FMC | https://10.40.0.71 |
| IDS (Grafana) | 10.40.0.10 | Web GUI | http://10.40.0.10:3000 |

---

## Complete Feature List — Section G

| Category | Feature | Device | Status |
|----------|---------|--------|--------|
| **BGP** | eBGP dual-ISP peering | Edge-R1/R2 | Phase 34 |
| **BGP** | iBGP between edges | Edge-R1/R2 | Phase 34 |
| **BGP** | AS-path prepending (ISP2 backup) | Edge-R2 | Phase 34 |
| **BGP** | Local-preference (ISP1 preferred) | Edge-R1 | Phase 34 |
| **BGP** | Route filtering (prefix-lists) | Edge-R1/R2 | Phase 34 |
| **BGP** | IP SLA failover (track ISP reachability) | Edge-R1/R2 | Phase 34 |
| **Security** | Bogon/RFC1918 anti-spoofing ACL | Edge-R1/R2 | Phase 34 |
| **Security** | uRPF strict on outside interfaces | Edge-R1/R2 | Phase 34 |
| **Firewall** | App-ID application identification | PA-VM | Phase 35 |
| **Firewall** | Threat Prevention (IPS signatures) | PA-VM | Phase 35 |
| **Firewall** | URL Filtering | PA-VM | Phase 35 |
| **Firewall** | SSL Forward Proxy (decrypt HTTPS) | PA-VM | Phase 35 |
| **Firewall** | File Blocking (strict) | PA-VM | Phase 35 |
| **Firewall** | Zone Protection (SYN/ICMP/UDP flood) | PA-VM | Phase 35 |
| **Firewall** | Port Scan + Host Sweep blocking | PA-VM | Phase 35 |
| **NAT** | Source NAT (inside/DMZ to internet) | PA-VM | Phase 35 |
| **NAT** | Destination NAT (internet to DMZ) | PA-VM | Phase 35 |
| **DMZ** | Private VLANs (server isolation) | DMZ-SW-1 | Phase 36 |
| **DMZ** | Web Server (NGINX + security headers) | Web Server | Phase 37 |
| **DMZ** | HTTPS redirect (force TLS) | Web Server | Phase 37 |
| **DMZ** | Fail2Ban (auto-ban brute-force) | Web + Mail | Phase 37 |
| **DMZ** | Mail Gateway (Postfix + Dovecot) | Mail Gateway | Phase 37 |
| **DMZ** | ClamAV (email antivirus scanning) | Mail Gateway | Phase 37 |
| **VPN** | IPsec IKEv2 site-to-site VPN | PA-VM | Phase 35.13 |
| **VPN** | IPsec tunnel to Branch Egypt | PA-VM + RouterBranchEgypt | Phase 41 |
| **VPN** | AES-256-GCM + SHA256 + DH14 | PA-VM | Phase 35.13 |
| **Logging** | DMZ syslog collector (isolated) | Log Collector | Phase 37 |
| **IPS** | Snort 3 inline inspection | FTDv | Phase 38 |
| **IPS** | AMP malware file inspection | FTDv | Phase 38 |
| **IPS** | File policy (block executables) | FTDv | Phase 38 |
| **IPS** | NSEL NetFlow security events | FTDv | Phase 38 |
| **Routing** | OSPF FTDv to Core integration | FTDv + CoreSW | Phase 39 |
| **Routing** | Default route origination (BGP to OSPF) | FTDv | Phase 39 |
| **Monitoring** | Firewall SNMP to IDS | PA-VM + FTDv | Phase 40 |
| **Monitoring** | Firewall syslog to collectors | PA-VM + FTDv | Phase 40 |
| **Monitoring** | Edge NetFlow to IDS | Edge-R1/R2 | Phase 40 |

## Phase Summary

| Phase | What | Devices |
|-------|------|---------|
| 33 | ISP Routers (BGP simulation) | ISP-1, ISP-2 |
| 34 | Edge Routers (eBGP + iBGP) | Edge-R1, Edge-R2 |
| 35 | Palo Alto PA-VM (zones, policies, NAT, threat) | PA-VM |
| 36 | DMZ Switch (PVLANs, isolation) | DMZ-SW-1 |
| 37 | DMZ Servers (Web, Mail, Log, Honeypot) | 4 Alpine VMs |
| 38 | Cisco FTDv (ACPs, IPS, AMP) | FTDv |
| 39 | OSPF Integration (FTDv to Core) | CoreSW1, CoreSW2 |
| 40 | Management Plane (VLAN 40, DNS, Syslog, SNMP, NetFlow) | SW-Sec-Mgmt, DNS, IDS |
| 41 | Branch Office Egypt (IPsec IKEv2 VPN) | RouterBranchEgypt, Win |

## Security Zones (Complete Network)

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
| DMZ-SW-1 with PVLAN isolation                             |
| Web (.10), Mail (.20), Honeypot (.50), Log (.60)               |
+-----------------------------------------------------------+
| INTERNAL FIREWALL (Cisco FTDv)                            |
| IPS (Snort 3), AMP, File Inspection, OSPF to Core        |
+-----------------------------------------------------------+
| INSIDE (Existing Campus - 10.0.0.0/8)                     |
| CoreSW1/2 > DistSW1-4 > AccSW1-12                        |
| 4 Buildings, 36 VPCs, OSPF totally stubby                 |
| HSRPv2, SNMPv3, Syslog, NetFlow, RSPAN                   |
+-----------------------------------------------------------+
```

## EVE-NG Resource Summary

| Component | Phase 1 (Campus) | Phase 2 (DMZ) | Total |
|-----------|------------------|---------------|-------|
| IOL Switches | 21 | 1 (DMZ-SW-1) | 22 |
| IOL Routers | 0 | 5 (ISPx2, Edgex2, BranchR) | 5 |
| PA-VM | 0 | 1 | 1 |
| FTDv | 0 | 1 | 1 |
| Alpine VMs | 7 | 5 (DMZx4 + Branch-WG) | 12 |
| Ubuntu Desktop | 1 (IDS) | 0 | 1 |
| VPCs | 36 | 0 | 36 |
| **Total RAM** | **~12 GB** | **~16 GB** | **~28 GB** |
| **Total devices** | **65** | **11** | **76** |

---

*HORUS (UTCNBOGYOU) — Enterprise Network — Section G: DMZ & Firewall*
*Phases 33-41 - ISP + BGP + Palo Alto + DMZ + Firepower + OSPF + Branch VPN*
*v21 Final — May 2026*

---

*HORUS (UTCNBOGYOU) — Section G4: FTDv + OSPF + Management*
*Phases 38-40 — v21 Final — May 2026*
