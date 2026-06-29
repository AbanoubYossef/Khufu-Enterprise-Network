# HORUS Project — UTCNBOGYOU Enterprise Network
> *An AI-Powered Enterprise Network Architecture with Protocol-Level Micro-Segmentation and XGBoost-Based Intrusion Detection*

---

# UTCNBOGYOU — Loopback Migration: Old → New IPs

**Per-device commands to change Loopback0 IPs from x.x.x.x to 10.255.0.x**
**Run on each device in order: OSPF router-id → Loopback0 → NTP → DNS → IP SLA**

> **WARNING:** Changing OSPF router-id requires `clear ip ospf process` — causes brief OSPF reconvergence. Plan a maintenance window.

---

## Migration Order

1. Change Loopback0 IP + OSPF router-id on all 8 L3 switches
2. `clear ip ospf process` on all 8 (do simultaneously to minimize flap)
3. Update NTP server references on all 21 switches
4. Update DNS server records
5. Update IP SLA targets on SrvSW1/SrvSW2
6. Update SNMP/Syslog/NetFlow source verification
7. Verify

---

# CoreSW1 — 1.1.1.1 → 10.255.0.1

```
conf t
interface Loopback0
 ip address 10.255.0.1 255.255.255.255

router ospf 1
 router-id 10.255.0.1
end

! After ALL switches are changed:
clear ip ospf process
! Confirm: yes
```

---

# CoreSW2 — 2.2.2.2 → 10.255.0.2

```
conf t
interface Loopback0
 ip address 10.255.0.2 255.255.255.255

router ospf 1
 router-id 10.255.0.2
end

clear ip ospf process
```

---

# DistSW1 — 3.3.3.3 → 10.255.0.3

```
conf t
interface Loopback0
 ip address 10.255.0.3 255.255.255.255

router ospf 1
 router-id 10.255.0.3
end

clear ip ospf process
```

---

# DistSW2 — 4.4.4.4 → 10.255.0.4

```
conf t
interface Loopback0
 ip address 10.255.0.4 255.255.255.255

router ospf 1
 router-id 10.255.0.4
end

clear ip ospf process
```

---

# DistSW3 — 5.5.5.5 → 10.255.0.5

```
conf t
interface Loopback0
 ip address 10.255.0.5 255.255.255.255

router ospf 1
 router-id 10.255.0.5
end

clear ip ospf process
```

---

# DistSW4 — 6.6.6.6 → 10.255.0.6

```
conf t
interface Loopback0
 ip address 10.255.0.6 255.255.255.255

router ospf 1
 router-id 10.255.0.6
end

clear ip ospf process
```

---

# SrvSW1 — 7.7.7.7 → 10.255.0.7

```
conf t
interface Loopback0
 ip address 10.255.0.7 255.255.255.255

router ospf 1
 router-id 10.255.0.7
end

clear ip ospf process
```

---

# SrvSW2 — 8.8.8.8 → 10.255.0.8

```
conf t
interface Loopback0
 ip address 10.255.0.8 255.255.255.255

router ospf 1
 router-id 10.255.0.8
end

clear ip ospf process
```

---

# NTP Server Update — All Switches That Point to CoreSW1

> Old NTP server: `1.1.1.1` → New: `10.255.0.1`

### CoreSW2, DistSW1, DistSW2, DistSW3, DistSW4, SrvSW1, SrvSW2

```
conf t
no ntp server 1.1.1.1 key 1 prefer
ntp server 10.255.0.1 key 1 prefer
end
```

### SW-Security-Mgmt

> Points to SrvSW1/SrvSW2 VLAN 40 IPs (10.40.0.252/.253) — no change needed. Those are SVI IPs, not loopbacks.

### AccSW1–12

> Point to local DistSW management VLAN IPs (10.99.x.1) — no change needed. Those are SVI IPs, not loopbacks.

---

# IP SLA Update — SrvSW2

> Old target: `2.2.2.2` (CoreSW2 loopback) → New: `10.255.0.2`

### SrvSW2

```
conf t
no ip sla 1
ip sla 1
 icmp-echo 10.255.0.2 source-interface Loopback0
 frequency 5
ip sla schedule 1 life forever start-time now
end
```

### SrvSW1

```
conf t
no ip sla 1
ip sla 1
 icmp-echo 10.255.0.1 source-interface Loopback0
 frequency 5
ip sla schedule 1 life forever start-time now
end
```

> IP SLA target was 8.8.8.8 — changed to 10.255.0.1 (CoreSW1 loopback).
> Old 8.8.8.8 accidentally routed to SrvSW2 (whose loopback WAS 8.8.8.8).
> With new loopbacks, 8.8.8.8 has no internal route → probe fails → unintended HSRP failover.

---

# Syslog Source Update

> `logging source-interface Loopback0` — no change needed on any switch. The command references the interface name, not the IP. The IP changes automatically when Loopback0 IP changes.

---

# NetFlow Source Update

> `ip flow-export source Loopback0` — same as syslog, references interface name. **No change needed.**

---

# SNMP Trap Source Update

> `snmp-server source-interface traps Loopback0` — references interface name. **No change needed.**

---

# DNS Server Update — 10.20.0.20

> Update all A and PTR records for switch loopbacks.

```bash
# On DNS server (10.20.0.20), edit /etc/dnsmasq.conf:
# Replace old loopback entries:

sed -i 's|address=/coresw1.utcnbogyou.local/1.1.1.1|address=/coresw1.utcnbogyou.local/10.255.0.1|' /etc/dnsmasq.conf
sed -i 's|address=/coresw2.utcnbogyou.local/2.2.2.2|address=/coresw2.utcnbogyou.local/10.255.0.2|' /etc/dnsmasq.conf
sed -i 's|address=/distsw1.utcnbogyou.local/3.3.3.3|address=/distsw1.utcnbogyou.local/10.255.0.3|' /etc/dnsmasq.conf
sed -i 's|address=/distsw2.utcnbogyou.local/4.4.4.4|address=/distsw2.utcnbogyou.local/10.255.0.4|' /etc/dnsmasq.conf
sed -i 's|address=/distsw3.utcnbogyou.local/5.5.5.5|address=/distsw3.utcnbogyou.local/10.255.0.5|' /etc/dnsmasq.conf
sed -i 's|address=/distsw4.utcnbogyou.local/6.6.6.6|address=/distsw4.utcnbogyou.local/10.255.0.6|' /etc/dnsmasq.conf
sed -i 's|address=/srvsw1.utcnbogyou.local/7.7.7.7|address=/srvsw1.utcnbogyou.local/10.255.0.7|' /etc/dnsmasq.conf
sed -i 's|address=/srvsw2.utcnbogyou.local/8.8.8.8|address=/srvsw2.utcnbogyou.local/10.255.0.8|' /etc/dnsmasq.conf

# Replace old PTR records:
sed -i 's|ptr-record=1.1.1.1.in-addr.arpa|ptr-record=1.0.255.10.in-addr.arpa|' /etc/dnsmasq.conf
sed -i 's|ptr-record=2.2.2.2.in-addr.arpa|ptr-record=2.0.255.10.in-addr.arpa|' /etc/dnsmasq.conf
sed -i 's|ptr-record=3.3.3.3.in-addr.arpa|ptr-record=3.0.255.10.in-addr.arpa|' /etc/dnsmasq.conf
sed -i 's|ptr-record=4.4.4.4.in-addr.arpa|ptr-record=4.0.255.10.in-addr.arpa|' /etc/dnsmasq.conf
sed -i 's|ptr-record=5.5.5.5.in-addr.arpa|ptr-record=5.0.255.10.in-addr.arpa|' /etc/dnsmasq.conf
sed -i 's|ptr-record=6.6.6.6.in-addr.arpa|ptr-record=6.0.255.10.in-addr.arpa|' /etc/dnsmasq.conf
sed -i 's|ptr-record=7.7.7.7.in-addr.arpa|ptr-record=7.0.255.10.in-addr.arpa|' /etc/dnsmasq.conf
sed -i 's|ptr-record=8.8.8.8.in-addr.arpa|ptr-record=8.0.255.10.in-addr.arpa|' /etc/dnsmasq.conf

rc-service dnsmasq restart
```

---

# Prometheus SNMP Targets Update — IDS VM (10.40.0.10)

> Edit `/etc/prometheus/prometheus.yml` on the IDS VM.

```bash
sed -i 's/- 1.1.1.1/- 10.255.0.1/' /etc/prometheus/prometheus.yml
sed -i 's/- 2.2.2.2/- 10.255.0.2/' /etc/prometheus/prometheus.yml
sed -i 's/- 3.3.3.3/- 10.255.0.3/' /etc/prometheus/prometheus.yml
sed -i 's/- 4.4.4.4/- 10.255.0.4/' /etc/prometheus/prometheus.yml
sed -i 's/- 5.5.5.5/- 10.255.0.5/' /etc/prometheus/prometheus.yml
sed -i 's/- 6.6.6.6/- 10.255.0.6/' /etc/prometheus/prometheus.yml
sed -i 's/- 7.7.7.7/- 10.255.0.7/' /etc/prometheus/prometheus.yml
sed -i 's/- 8.8.8.8    # SrvSW2/- 10.255.0.8    # SrvSW2/' /etc/prometheus/prometheus.yml

sudo systemctl restart prometheus
```

---

# Verification

### OSPF

```
show ip ospf
! Verify new router-id on each switch

show ip ospf neighbor
! All should be FULL with new router-ids
```

### Loopback

```
show ip interface Loopback0
! Verify new IP: 10.255.0.x
```

### NTP

```
show ntp associations
! Verify peer is 10.255.0.1 (not 1.1.1.1)

show ntp status
! Should be synchronized
```

### DNS

```
ping coresw1.utcnbogyou.local
! Should resolve to 10.255.0.1

ping srvsw2.utcnbogyou.local
! Should resolve to 10.255.0.8
```

### IP SLA

```
! On SrvSW2:
show ip sla statistics
! Target should be 10.255.0.2, Return code: OK
```

### SNMP

```
! From IDS VM:
snmpwalk -v3 -u SNMP-MONITOR -l authPriv -a SHA \
  -A 'Ci$c0@UTCN123' -x AES -X 'Ci$c0@UTCN123' \
  10.255.0.7 sysDescr
! Should return SrvSW1 system description
```

### Syslog

```
! On IDS VM:
tail -f /var/log/network/switches.log
! Source IPs should now show 10.255.0.x for L3 switches
! Per-switch log files: /var/log/network/10.255.0.1.log etc.
```

---

## Summary — What Changes vs What Stays

| Item | Changes? | Old → New |
|------|----------|-----------|
| Loopback0 IP | ✅ YES | x.x.x.x → 10.255.0.x |
| OSPF router-id | ✅ YES | x.x.x.x → 10.255.0.x |
| NTP server (7 switches) | ✅ YES | 1.1.1.1 → 10.255.0.1 |
| IP SLA target (SrvSW2) | ✅ YES | 2.2.2.2 → 10.255.0.2 |
| DNS A/PTR records | ✅ YES | old IPs → 10.255.0.x |
| Prometheus targets | ✅ YES | old IPs → 10.255.0.x |
| IP SLA target (SrvSW1) | ✅ YES | 8.8.8.8 → 10.255.0.1 (CoreSW1) |
| NTP server (AccSW1-12) | ❌ NO | stays 10.99.x.1 (SVI IPs) |
| NTP server (SW-Sec-Mgmt) | ❌ NO | stays 10.40.0.252/.253 |
| Syslog source-interface | ❌ NO | references Loopback0 name |
| NetFlow source | ❌ NO | references Loopback0 name |
| SNMP trap source | ❌ NO | references Loopback0 name |
| HSRP VIPs | ❌ NO | stays .254 / .1 |
| SVI IPs | ❌ NO | stays 10.x.x.x |
| Port-channel IPs | ❌ NO | stays 10.0.x.x |
| Server IPs | ❌ NO | stays 10.20-40.x.x |

---


---

## Section G — New Loopbacks (No Migration Needed)

> These devices are new — loopbacks assigned from scratch.

| Device | Loopback0 | Notes |
|--------|-----------|-------|
| Edge-R1 | 10.255.0.11 | BGP router-id |
| Edge-R2 | 10.255.0.12 | BGP router-id |
| FTDv | 10.255.0.9 | OSPF router-id |
| RouterBranchEgypt | 10.255.0.21 | Branch identifier |
| ISP-1 | 8.8.8.1 | External (not 10.255.0.x) |
| ISP-2 | 8.8.8.2 | External (not 10.255.0.x) |

### Complete Loopback Map — 10.255.0.x/32

```
10.255.0.1  — CoreSW1
10.255.0.2  — CoreSW2
10.255.0.3  — DistSW1
10.255.0.4  — DistSW2
10.255.0.5  — DistSW3
10.255.0.6  — DistSW4
10.255.0.7  — SrvSW1
10.255.0.8  — SrvSW2
10.255.0.9  — FTDv
10.255.0.10 — (reserved)
10.255.0.11 — Edge-R1
10.255.0.12 — Edge-R2
10.255.0.13-20 — (reserved for future)
10.255.0.21 — RouterBranchEgypt
10.255.0.22-29 — (reserved for future branches)
```

---

*HORUS (UTCNBOGYOU) — Loopback Migration + Complete Map*
*v21 Final — May 2026*
