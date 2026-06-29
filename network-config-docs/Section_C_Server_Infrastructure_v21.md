# HORUS Project — UTCNBOGYOU Enterprise Network
> *An AI-Powered Enterprise Network Architecture with Protocol-Level Micro-Segmentation and XGBoost-Based Intrusion Detection*

---

# HORUS — UTCNBOGYOU Enterprise Network — Section C: Server Infrastructure

**DHCP · DNS · NTP · FTP · Database · DHCP Relay**
**Alpine VMs (dnsmasq, vsftpd, MariaDB) + Cisco switch configs**

> **This section covers:**
> - Phase 11 — DHCP Server (Alpine dnsmasq) + DHCP Relay (`ip helper-address`)
> - Phase 12 — DNS Server (Alpine dnsmasq) + DNS client on switches
> - Phase 13 — NTP Hierarchy (CoreSW1 master + all switches)
> - Phase 14 — FTP Server (Alpine vsftpd on File-Server)
> - Phase 15 — Database Server (Alpine MariaDB on Database-Server)

---

## Server Reference

| Server | IP | VLAN | Gateway | Service |
|--------|----|------|---------|---------|
| App-Server | 10.20.0.10 | 20 | 10.20.0.252 | Primary DHCP |
| App-Server-Backup | 10.20.0.11 | 20 | 10.20.0.252 | Secondary DHCP |
| DNS-Server | 10.20.0.20 | 20 | 10.20.0.253 | DNS (dnsmasq) |
| File-Server | 10.21.0.10 | 21 | 10.21.0.252 | FTP (vsftpd) |
| File-Server-Backup | 10.21.0.11 | 21 | 10.21.0.252 | FTP backup |
| Database-Server | 10.30.0.10 | 30 | 10.30.0.252 | MariaDB |

> **IOL Note:** All gateways use SrvSW1/SrvSW2 real IPs, NOT HSRP VIP, due to IOL ARP bug.

---

# Phase 11 — DHCP Server + DHCP Relay

> **Two parts:**
> 1. Alpine VM dnsmasq config (DHCP server side)
> 2. `ip helper-address` on distribution + server SVIs (switch side)

---

## Part A — DHCP Server (Alpine dnsmasq)

### Primary DHCP Server — 10.20.0.10 (App-Server)

#### Network config

```bash
cat > /etc/network/interfaces << 'EOF'
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
  address 10.20.0.10
  netmask 255.255.255.0
  gateway 10.20.0.252
EOF

echo "nameserver 10.20.0.20" > /etc/resolv.conf
echo "nameserver 8.8.8.8" >> /etc/resolv.conf

rc-service networking restart
```

#### Install dnsmasq

```bash
apk update
apk add dnsmasq
rc-update add dnsmasq default
```

#### DHCP config — ranges .20 to .110

```bash
cat > /etc/dnsmasq.d/dhcp.conf << 'EOF'
# === Primary DHCP — ranges .20 to .110 ===

# Building 1
dhcp-range=vlan110,10.10.1.20,10.10.1.110,255.255.255.0,24h
dhcp-option=vlan110,3,10.10.1.254
dhcp-option=vlan110,6,10.20.0.20,8.8.8.8
dhcp-option=vlan110,15,utcnbogyou.local

dhcp-range=vlan111,10.11.1.20,10.11.1.110,255.255.255.0,24h
dhcp-option=vlan111,3,10.11.1.254
dhcp-option=vlan111,6,10.20.0.20,8.8.8.8
dhcp-option=vlan111,15,utcnbogyou.local

dhcp-range=vlan112,10.12.1.20,10.12.1.110,255.255.255.0,24h
dhcp-option=vlan112,3,10.12.1.254
dhcp-option=vlan112,6,10.20.0.20,8.8.8.8
dhcp-option=vlan112,15,utcnbogyou.local

dhcp-range=vlan113,10.13.1.20,10.13.1.110,255.255.255.0,24h
dhcp-option=vlan113,3,10.13.1.254
dhcp-option=vlan113,6,10.20.0.20,8.8.8.8
dhcp-option=vlan113,15,utcnbogyou.local

dhcp-range=vlan150,10.50.1.20,10.50.1.110,255.255.255.0,24h
dhcp-option=vlan150,3,10.50.1.254
dhcp-option=vlan150,6,10.20.0.20,8.8.8.8
dhcp-option=vlan150,15,utcnbogyou.local

dhcp-range=vlan151,10.51.1.20,10.51.1.110,255.255.255.0,24h
dhcp-option=vlan151,3,10.51.1.254
dhcp-option=vlan151,6,10.20.0.20,8.8.8.8
dhcp-option=vlan151,15,utcnbogyou.local

dhcp-range=vlan152,10.52.1.20,10.52.1.110,255.255.255.0,24h
dhcp-option=vlan152,3,10.52.1.254
dhcp-option=vlan152,6,10.20.0.20,8.8.8.8
dhcp-option=vlan152,15,utcnbogyou.local

# Building 2
dhcp-range=vlan210,10.10.2.20,10.10.2.110,255.255.255.0,24h
dhcp-option=vlan210,3,10.10.2.254
dhcp-option=vlan210,6,10.20.0.20,8.8.8.8
dhcp-option=vlan210,15,utcnbogyou.local

dhcp-range=vlan211,10.11.2.20,10.11.2.110,255.255.255.0,24h
dhcp-option=vlan211,3,10.11.2.254
dhcp-option=vlan211,6,10.20.0.20,8.8.8.8
dhcp-option=vlan211,15,utcnbogyou.local

dhcp-range=vlan212,10.12.2.20,10.12.2.110,255.255.255.0,24h
dhcp-option=vlan212,3,10.12.2.254
dhcp-option=vlan212,6,10.20.0.20,8.8.8.8
dhcp-option=vlan212,15,utcnbogyou.local

dhcp-range=vlan213,10.13.2.20,10.13.2.110,255.255.255.0,24h
dhcp-option=vlan213,3,10.13.2.254
dhcp-option=vlan213,6,10.20.0.20,8.8.8.8
dhcp-option=vlan213,15,utcnbogyou.local

dhcp-range=vlan250,10.50.2.20,10.50.2.110,255.255.255.0,24h
dhcp-option=vlan250,3,10.50.2.254
dhcp-option=vlan250,6,10.20.0.20,8.8.8.8
dhcp-option=vlan250,15,utcnbogyou.local

dhcp-range=vlan251,10.51.2.20,10.51.2.110,255.255.255.0,24h
dhcp-option=vlan251,3,10.51.2.254
dhcp-option=vlan251,6,10.20.0.20,8.8.8.8
dhcp-option=vlan251,15,utcnbogyou.local

dhcp-range=vlan252,10.52.2.20,10.52.2.110,255.255.255.0,24h
dhcp-option=vlan252,3,10.52.2.254
dhcp-option=vlan252,6,10.20.0.20,8.8.8.8
dhcp-option=vlan252,15,utcnbogyou.local

# Building 3
dhcp-range=vlan310,10.10.3.20,10.10.3.110,255.255.255.0,24h
dhcp-option=vlan310,3,10.10.3.254
dhcp-option=vlan310,6,10.20.0.20,8.8.8.8
dhcp-option=vlan310,15,utcnbogyou.local

dhcp-range=vlan311,10.11.3.20,10.11.3.110,255.255.255.0,24h
dhcp-option=vlan311,3,10.11.3.254
dhcp-option=vlan311,6,10.20.0.20,8.8.8.8
dhcp-option=vlan311,15,utcnbogyou.local

dhcp-range=vlan312,10.12.3.20,10.12.3.110,255.255.255.0,24h
dhcp-option=vlan312,3,10.12.3.254
dhcp-option=vlan312,6,10.20.0.20,8.8.8.8
dhcp-option=vlan312,15,utcnbogyou.local

dhcp-range=vlan313,10.13.3.20,10.13.3.110,255.255.255.0,24h
dhcp-option=vlan313,3,10.13.3.254
dhcp-option=vlan313,6,10.20.0.20,8.8.8.8
dhcp-option=vlan313,15,utcnbogyou.local

dhcp-range=vlan350,10.50.3.20,10.50.3.110,255.255.255.0,24h
dhcp-option=vlan350,3,10.50.3.254
dhcp-option=vlan350,6,10.20.0.20,8.8.8.8
dhcp-option=vlan350,15,utcnbogyou.local

dhcp-range=vlan351,10.51.3.20,10.51.3.110,255.255.255.0,24h
dhcp-option=vlan351,3,10.51.3.254
dhcp-option=vlan351,6,10.20.0.20,8.8.8.8
dhcp-option=vlan351,15,utcnbogyou.local

dhcp-range=vlan352,10.52.3.20,10.52.3.110,255.255.255.0,24h
dhcp-option=vlan352,3,10.52.3.254
dhcp-option=vlan352,6,10.20.0.20,8.8.8.8
dhcp-option=vlan352,15,utcnbogyou.local

# Building 4
dhcp-range=vlan410,10.10.4.20,10.10.4.110,255.255.255.0,24h
dhcp-option=vlan410,3,10.10.4.254
dhcp-option=vlan410,6,10.20.0.20,8.8.8.8
dhcp-option=vlan410,15,utcnbogyou.local

dhcp-range=vlan411,10.11.4.20,10.11.4.110,255.255.255.0,24h
dhcp-option=vlan411,3,10.11.4.254
dhcp-option=vlan411,6,10.20.0.20,8.8.8.8
dhcp-option=vlan411,15,utcnbogyou.local

dhcp-range=vlan412,10.12.4.20,10.12.4.110,255.255.255.0,24h
dhcp-option=vlan412,3,10.12.4.254
dhcp-option=vlan412,6,10.20.0.20,8.8.8.8
dhcp-option=vlan412,15,utcnbogyou.local

dhcp-range=vlan413,10.13.4.20,10.13.4.110,255.255.255.0,24h
dhcp-option=vlan413,3,10.13.4.254
dhcp-option=vlan413,6,10.20.0.20,8.8.8.8
dhcp-option=vlan413,15,utcnbogyou.local

dhcp-range=vlan450,10.50.4.20,10.50.4.110,255.255.255.0,24h
dhcp-option=vlan450,3,10.50.4.254
dhcp-option=vlan450,6,10.20.0.20,8.8.8.8
dhcp-option=vlan450,15,utcnbogyou.local

dhcp-range=vlan451,10.51.4.20,10.51.4.110,255.255.255.0,24h
dhcp-option=vlan451,3,10.51.4.254
dhcp-option=vlan451,6,10.20.0.20,8.8.8.8
dhcp-option=vlan451,15,utcnbogyou.local

dhcp-range=vlan452,10.52.4.20,10.52.4.110,255.255.255.0,24h
dhcp-option=vlan452,3,10.52.4.254
dhcp-option=vlan452,6,10.20.0.20,8.8.8.8
dhcp-option=vlan452,15,utcnbogyou.local
EOF

rc-service dnsmasq restart
```

---

### Secondary DHCP Server — 10.20.0.11 (App-Server-Backup)

#### Network config

```bash
cat > /etc/network/interfaces << 'EOF'
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
  address 10.20.0.11
  netmask 255.255.255.0
  gateway 10.20.0.252
EOF

echo "nameserver 10.20.0.20" > /etc/resolv.conf
echo "nameserver 8.8.8.8" >> /etc/resolv.conf

rc-service networking restart
```

#### Install + config

```bash
apk update
apk add dnsmasq
rc-update add dnsmasq default
```

> Same structure as primary but ranges .111 to .200 for split-scope failover.

```bash
cat > /etc/dnsmasq.d/dhcp.conf << 'EOF'
# === Secondary DHCP — ranges .111 to .200 ===
# Building 1
dhcp-range=vlan110,10.10.1.111,10.10.1.200,255.255.255.0,24h
dhcp-option=vlan110,3,10.10.1.254
dhcp-option=vlan110,6,10.20.0.20,8.8.8.8
dhcp-option=vlan110,15,utcnbogyou.local

dhcp-range=vlan111,10.11.1.111,10.11.1.200,255.255.255.0,24h
dhcp-option=vlan111,3,10.11.1.254
dhcp-option=vlan111,6,10.20.0.20,8.8.8.8
dhcp-option=vlan111,15,utcnbogyou.local

dhcp-range=vlan112,10.12.1.111,10.12.1.200,255.255.255.0,24h
dhcp-option=vlan112,3,10.12.1.254
dhcp-option=vlan112,6,10.20.0.20,8.8.8.8
dhcp-option=vlan112,15,utcnbogyou.local

dhcp-range=vlan113,10.13.1.111,10.13.1.200,255.255.255.0,24h
dhcp-option=vlan113,3,10.13.1.254
dhcp-option=vlan113,6,10.20.0.20,8.8.8.8
dhcp-option=vlan113,15,utcnbogyou.local

dhcp-range=vlan150,10.50.1.111,10.50.1.200,255.255.255.0,24h
dhcp-option=vlan150,3,10.50.1.254
dhcp-option=vlan150,6,10.20.0.20,8.8.8.8
dhcp-option=vlan150,15,utcnbogyou.local

dhcp-range=vlan151,10.51.1.111,10.51.1.200,255.255.255.0,24h
dhcp-option=vlan151,3,10.51.1.254
dhcp-option=vlan151,6,10.20.0.20,8.8.8.8
dhcp-option=vlan151,15,utcnbogyou.local

dhcp-range=vlan152,10.52.1.111,10.52.1.200,255.255.255.0,24h
dhcp-option=vlan152,3,10.52.1.254
dhcp-option=vlan152,6,10.20.0.20,8.8.8.8
dhcp-option=vlan152,15,utcnbogyou.local

# Repeat same pattern for B2 (vlan210-213, 250-252 with .111-.200)
# Repeat same pattern for B3 (vlan310-313, 350-352 with .111-.200)
# Repeat same pattern for B4 (vlan410-413, 450-452 with .111-.200)
EOF

rc-service dnsmasq restart
```

---

## Part B — DHCP Relay (`ip helper-address` on switches)

> Applied to every SVI that serves end-users.

### DistSW1

```
conf t
interface Vlan110
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan111
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan112
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan113
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan150
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan151
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan152
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan210
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan211
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan212
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan213
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan250
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan251
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan252
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
end
```

### DistSW2

```
conf t
interface Vlan210
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan211
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan212
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan213
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan250
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan251
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan252
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan110
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan111
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan112
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan113
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan150
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan151
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan152
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
end
```

### DistSW3

```
conf t
interface Vlan310
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan311
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan312
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan313
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan350
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan351
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan352
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan410
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan411
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan412
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan413
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan450
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan451
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan452
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
end
```

### DistSW4

```
conf t
interface Vlan410
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan411
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan412
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan413
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan450
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan451
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan452
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan310
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan311
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan312
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan313
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan350
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan351
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan352
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
end
```

### SrvSW1

```
conf t
interface Vlan20
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan21
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
end
```

### SrvSW2

```
conf t
interface Vlan20
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
interface Vlan21
 ip helper-address 10.20.0.10
 ip helper-address 10.20.0.11
end
```

### DHCP Verification

```
! On a VPC:
VPC> ip dhcp
! Should get IP, gateway .254, DNS 10.20.0.20
```

---

# Phase 12 — DNS Server + DNS Client

---

## Part A — DNS Server (Alpine dnsmasq — 10.20.0.20)

> DNS only (no DHCP). Connected to SrvSW2 e2/3 on VLAN 20.

### Network config

```bash
cat > /etc/network/interfaces << 'EOF'
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
  address 10.20.0.20
  netmask 255.255.255.0
  gateway 10.20.0.253
EOF

echo "nameserver 8.8.8.8" > /etc/resolv.conf
rc-service networking restart
```

### Install dnsmasq

```bash
apk update
apk add dnsmasq
rc-update add dnsmasq default
```

### DNS config

```bash
cat > /etc/dnsmasq.conf << 'EOF'
interface=eth0
bind-interfaces
domain-needed
bogus-priv
no-resolv
server=8.8.8.8
server=1.1.1.1
domain=utcnbogyou.local
local=/utcnbogyou.local/

# === Forward DNS — Servers ===
address=/app-server.utcnbogyou.local/10.20.0.10
address=/app-bkp.utcnbogyou.local/10.20.0.11
address=/dns.utcnbogyou.local/10.20.0.20
address=/file-server.utcnbogyou.local/10.21.0.10
address=/file-bkp.utcnbogyou.local/10.21.0.11
address=/database.utcnbogyou.local/10.30.0.10
address=/ids.utcnbogyou.local/10.40.0.10
address=/tacacs.utcnbogyou.local/10.40.0.60
address=/radius.utcnbogyou.local/10.40.0.61

# === Forward DNS — FTP alias ===
address=/ftp.utcnbogyou.local/10.21.0.10

# === Forward DNS — Switch Loopbacks ===
address=/coresw1.utcnbogyou.local/10.255.0.1
address=/coresw2.utcnbogyou.local/10.255.0.2
address=/distsw1.utcnbogyou.local/10.255.0.3
address=/distsw2.utcnbogyou.local/10.255.0.4
address=/distsw3.utcnbogyou.local/10.255.0.5
address=/distsw4.utcnbogyou.local/10.255.0.6
address=/srvsw1.utcnbogyou.local/10.255.0.7
address=/srvsw2.utcnbogyou.local/10.255.0.8

# === Reverse PTR ===
ptr-record=10.0.20.10.in-addr.arpa,app-server.utcnbogyou.local
ptr-record=11.0.20.10.in-addr.arpa,app-bkp.utcnbogyou.local
ptr-record=20.0.20.10.in-addr.arpa,dns.utcnbogyou.local
ptr-record=10.0.21.10.in-addr.arpa,file-server.utcnbogyou.local
ptr-record=11.0.21.10.in-addr.arpa,file-bkp.utcnbogyou.local
ptr-record=10.0.30.10.in-addr.arpa,database.utcnbogyou.local
ptr-record=10.0.40.10.in-addr.arpa,ids.utcnbogyou.local
ptr-record=60.0.40.10.in-addr.arpa,tacacs.utcnbogyou.local
ptr-record=61.0.40.10.in-addr.arpa,radius.utcnbogyou.local
ptr-record=1.0.255.10.in-addr.arpa,coresw1.utcnbogyou.local
ptr-record=2.0.255.10.in-addr.arpa,coresw2.utcnbogyou.local
ptr-record=3.0.255.10.in-addr.arpa,distsw1.utcnbogyou.local
ptr-record=4.0.255.10.in-addr.arpa,distsw2.utcnbogyou.local
ptr-record=5.0.255.10.in-addr.arpa,distsw3.utcnbogyou.local
ptr-record=6.0.255.10.in-addr.arpa,distsw4.utcnbogyou.local
ptr-record=7.0.255.10.in-addr.arpa,srvsw1.utcnbogyou.local
ptr-record=8.0.255.10.in-addr.arpa,srvsw2.utcnbogyou.local

log-queries
log-facility=/var/log/dnsmasq.log
EOF

rc-service dnsmasq restart
```

---

## Part B — DNS Client (All 21 switches)

```
conf t
ip domain-lookup
ip name-server 10.20.0.20
ip domain-name utcnbogyou.local
end
```

### DNS Verification

```
ping app-server.utcnbogyou.local
! Should resolve to 10.20.0.10

ping ftp.utcnbogyou.local
! Should resolve to 10.21.0.10
```

---

# Phase 13 — NTP

---

## NTP Hierarchy

```
Stratum 3:  CoreSW1 (ntp master 3)
     |
Stratum 4:  CoreSW2, DistSW1-4, SrvSW1/2
            (unicast to 10.255.0.1, key 1)
     |
Stratum 5:  AccSW1-12 (local DistSW mgmt IP)
            SW-Security-Mgmt (SrvSW1/2 VLAN 40 IP)
```

### CoreSW1 — NTP Master (Stratum 3)

```
conf t
ntp master 3
ntp authentication-key 1 md5 Ci$c0@UTCN123
ntp authenticate
ntp trusted-key 1
end
```

### CoreSW2, DistSW1, DistSW2, DistSW3, DistSW4, SrvSW1, SrvSW2 — Stratum 4

```
conf t
ntp authentication-key 1 md5 Ci$c0@UTCN123
ntp authenticate
ntp trusted-key 1
ntp server 10.255.0.1 key 1 prefer
end
```

### SW-Security-Mgmt — Stratum 5

```
conf t
ntp authentication-key 1 md5 Ci$c0@UTCN123
ntp authenticate
ntp trusted-key 1
ntp server 10.40.0.252 key 1 prefer
ntp server 10.40.0.253 key 1
end
```

### AccSW1, AccSW2, AccSW3 — B1 Stratum 5

```
conf t
ntp authentication-key 1 md5 Ci$c0@UTCN123
ntp authenticate
ntp trusted-key 1
ntp server 10.99.1.1 key 1 prefer
end
```

### AccSW4, AccSW5, AccSW6 — B2 Stratum 5

```
conf t
ntp authentication-key 1 md5 Ci$c0@UTCN123
ntp authenticate
ntp trusted-key 1
ntp server 10.99.2.1 key 1 prefer
end
```

### AccSW7, AccSW8, AccSW9 — B3 Stratum 5

```
conf t
ntp authentication-key 1 md5 Ci$c0@UTCN123
ntp authenticate
ntp trusted-key 1
ntp server 10.99.3.1 key 1 prefer
end
```

### AccSW10, AccSW11, AccSW12 — B4 Stratum 5

```
conf t
ntp authentication-key 1 md5 Ci$c0@UTCN123
ntp authenticate
ntp trusted-key 1
ntp server 10.99.4.1 key 1 prefer
end
```

### NTP Verification

```
show ntp status
! Clock is synchronized, stratum 3/4/5

show ntp associations
show clock
```

---

# Phase 14 — FTP Server (Alpine vsftpd)

> File-Server (10.21.0.10) on VLAN 21, connected to SrvSW1 e2/1.
> Provides centralized file storage for all buildings.

---

## Network config — File-Server (10.21.0.10)

```bash
cat > /etc/network/interfaces << 'EOF'
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
  address 10.21.0.10
  netmask 255.255.255.0
  gateway 10.21.0.252
EOF

echo "nameserver 10.20.0.20" > /etc/resolv.conf
echo "nameserver 8.8.8.8" >> /etc/resolv.conf

rc-service networking restart
```

## Install vsftpd

```bash
apk update
apk add vsftpd
rc-update add vsftpd default
```

## Create FTP directory structure

```bash
# Shared directories per department
mkdir -p /srv/ftp/general
mkdir -p /srv/ftp/finance
mkdir -p /srv/ftp/hr
mkdir -p /srv/ftp/it-admin
mkdir -p /srv/ftp/public

# Set permissions
chmod 755 /srv/ftp
chmod 770 /srv/ftp/general
chmod 770 /srv/ftp/finance
chmod 770 /srv/ftp/hr
chmod 770 /srv/ftp/it-admin
chmod 755 /srv/ftp/public
```

## Create FTP users

```bash
# Create FTP group
addgroup ftpusers

# Department users
adduser -D -h /srv/ftp/general -G ftpusers -s /sbin/nologin ftp-general
adduser -D -h /srv/ftp/finance -G ftpusers -s /sbin/nologin ftp-finance
adduser -D -h /srv/ftp/hr -G ftpusers -s /sbin/nologin ftp-hr
adduser -D -h /srv/ftp/it-admin -G ftpusers -s /sbin/nologin ftp-admin

# Set passwords
echo "ftp-general:Ci\$c0@UTCN123" | chpasswd
echo "ftp-finance:Ci\$c0@UTCN123" | chpasswd
echo "ftp-hr:Ci\$c0@UTCN123" | chpasswd
echo "ftp-admin:Ci\$c0@UTCN123" | chpasswd

# Set directory ownership
chown ftp-general:ftpusers /srv/ftp/general
chown ftp-finance:ftpusers /srv/ftp/finance
chown ftp-hr:ftpusers /srv/ftp/hr
chown ftp-admin:ftpusers /srv/ftp/it-admin
chown nobody:nobody /srv/ftp/public
```

## vsftpd config

```bash
cat > /etc/vsftpd/vsftpd.conf << 'EOF'
# === UTCNBOGYOU FTP Server ===

# Standalone mode
listen=YES
listen_address=10.21.0.10

# Disable anonymous access
anonymous_enable=NO

# Enable local users
local_enable=YES
write_enable=YES
local_umask=022

# Chroot users to their home directory
chroot_local_user=YES
allow_writeable_chroot=YES

# Passive mode (for NAT/firewall compatibility)
pasv_enable=YES
pasv_min_port=49152
pasv_max_port=49200
pasv_address=10.21.0.10

# Logging
xferlog_enable=YES
xferlog_file=/var/log/vsftpd.log
log_ftp_protocol=YES

# Security
ssl_enable=NO
tcp_wrappers=NO
userlist_enable=YES
userlist_deny=NO
userlist_file=/etc/vsftpd/user_list

# Connection limits
max_clients=50
max_per_ip=5
idle_session_timeout=300
data_connection_timeout=120

# Banner
ftpd_banner=UTCNBOGYOU FTP Server - Authorized Access Only
EOF
```

## FTP user whitelist

```bash
cat > /etc/vsftpd/user_list << 'EOF'
ftp-general
ftp-finance
ftp-hr
ftp-admin
EOF
```

## Start vsftpd

```bash
rc-service vsftpd start
```

---

## File-Server-Backup (10.21.0.11) — Optional rsync mirror

> Connected to SrvSW2 e2/1 on VLAN 21.

```bash
# Network
cat > /etc/network/interfaces << 'EOF'
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
  address 10.21.0.11
  netmask 255.255.255.0
  gateway 10.21.0.252
EOF

echo "nameserver 10.20.0.20" > /etc/resolv.conf
rc-service networking restart

# Install same FTP + rsync
apk update
apk add vsftpd rsync
rc-update add vsftpd default

# Copy same vsftpd config as primary (change listen_address to 10.21.0.11)
# Copy same users and directories

# Cron job to sync from primary every hour
cat > /etc/periodic/hourly/ftp-sync << 'EOF'
#!/bin/sh
rsync -avz --delete ftp-admin@10.21.0.10:/srv/ftp/ /srv/ftp/ 2>/dev/null
EOF
chmod +x /etc/periodic/hourly/ftp-sync
```

---

## FTP Verification

```bash
# From any machine on the network:
ftp 10.21.0.10
# Login: ftp-admin / Ci$c0@UTCN123
# ls, put, get should work

# Or test with DNS name:
ftp ftp.utcnbogyou.local
```

---

# Phase 15 — Database Server (Alpine MariaDB)

> Database-Server (10.30.0.10) on VLAN 30, connected to SrvSW2 e2/0.
> Only App-Servers and File-Servers should access the database (enforced by VACLs in Security section).

---

## Network config — Database-Server (10.30.0.10)

```bash
cat > /etc/network/interfaces << 'EOF'
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
  address 10.30.0.10
  netmask 255.255.255.0
  gateway 10.30.0.252
EOF

echo "nameserver 10.20.0.20" > /etc/resolv.conf
echo "nameserver 8.8.8.8" >> /etc/resolv.conf

rc-service networking restart
```

## Install MariaDB

```bash
apk update
apk add mariadb mariadb-client
```

## Initialize database

```bash
# Create data directory
mkdir -p /var/lib/mysql
chown mysql:mysql /var/lib/mysql

# Initialize
/etc/init.d/mariadb setup

# Start
rc-update add mariadb default
rc-service mariadb start
```

## Secure installation

```bash
# Run secure installation script
mysql_secure_installation << 'EOF'

y
Ci$c0@UTCN123
Ci$c0@UTCN123
y
y
y
y
EOF
```

> Answers in order: current root password (empty), set root password (y), new password, confirm, remove anonymous users (y), disallow root remote login (y), remove test db (y), reload privileges (y).

## MariaDB server config

```bash
cat > /etc/my.cnf.d/server.cnf << 'EOF'
[mysqld]
# === UTCNBOGYOU Database Server ===

# Network
bind-address = 10.30.0.10
port = 3306

# Character set
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

# Storage engine
default-storage-engine = InnoDB

# InnoDB settings
innodb_buffer_pool_size = 128M
innodb_log_file_size = 32M
innodb_flush_log_at_trx_commit = 1
innodb_file_per_table = ON

# Connections
max_connections = 100
max_connect_errors = 10

# Logging
general_log = OFF
general_log_file = /var/log/mysql/general.log
slow_query_log = ON
slow_query_log_file = /var/log/mysql/slow.log
long_query_time = 2

# Security
local-infile = 0
skip-symbolic-links
EOF

# Create log directory
mkdir -p /var/log/mysql
chown mysql:mysql /var/log/mysql

rc-service mariadb restart
```

## Create application database and users

```bash
mysql -u root -p'Ci$c0@UTCN123' << 'SQLEOF'
-- === Enterprise database ===
CREATE DATABASE IF NOT EXISTS utcnbogyou_db
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

USE utcnbogyou_db;

-- === Tables ===
CREATE TABLE IF NOT EXISTS employees (
  id INT AUTO_INCREMENT PRIMARY KEY,
  employee_id VARCHAR(20) NOT NULL UNIQUE,
  first_name VARCHAR(50) NOT NULL,
  last_name VARCHAR(50) NOT NULL,
  department ENUM('General','Finance','HR','IT-Admin') NOT NULL,
  building ENUM('B1','B2','B3','B4') NOT NULL,
  email VARCHAR(100),
  phone VARCHAR(20),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS inventory (
  id INT AUTO_INCREMENT PRIMARY KEY,
  asset_tag VARCHAR(30) NOT NULL UNIQUE,
  asset_type ENUM('Desktop','Laptop','Phone','Printer','Switch','Server') NOT NULL,
  location VARCHAR(50),
  assigned_to INT,
  status ENUM('Active','Inactive','Maintenance') DEFAULT 'Active',
  purchase_date DATE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (assigned_to) REFERENCES employees(id)
);

CREATE TABLE IF NOT EXISTS network_logs (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  source_ip VARCHAR(45),
  destination_ip VARCHAR(45),
  protocol VARCHAR(10),
  port INT,
  action ENUM('ALLOW','DENY','DROP'),
  description TEXT,
  INDEX idx_timestamp (timestamp),
  INDEX idx_source (source_ip),
  INDEX idx_action (action)
);

-- === Application users ===

-- App-Server user (read/write from 10.20.0.10 and 10.20.0.11)
CREATE USER IF NOT EXISTS 'app_user'@'10.20.0.10'
  IDENTIFIED BY 'Ci$c0@UTCN123';
CREATE USER IF NOT EXISTS 'app_user'@'10.20.0.11'
  IDENTIFIED BY 'Ci$c0@UTCN123';

GRANT SELECT, INSERT, UPDATE, DELETE ON utcnbogyou_db.* TO 'app_user'@'10.20.0.10';
GRANT SELECT, INSERT, UPDATE, DELETE ON utcnbogyou_db.* TO 'app_user'@'10.20.0.11';

-- File-Server user (read-only from 10.21.0.10 and 10.21.0.11)
CREATE USER IF NOT EXISTS 'file_user'@'10.21.0.10'
  IDENTIFIED BY 'Ci$c0@UTCN123';
CREATE USER IF NOT EXISTS 'file_user'@'10.21.0.11'
  IDENTIFIED BY 'Ci$c0@UTCN123';

GRANT SELECT ON utcnbogyou_db.* TO 'file_user'@'10.21.0.10';
GRANT SELECT ON utcnbogyou_db.* TO 'file_user'@'10.21.0.11';

-- IDS user (insert logs from 10.40.0.10)
CREATE USER IF NOT EXISTS 'ids_user'@'10.40.0.10'
  IDENTIFIED BY 'Ci$c0@UTCN123';

GRANT SELECT, INSERT ON utcnbogyou_db.network_logs TO 'ids_user'@'10.40.0.10';

-- Read-only backup user (for replication/backup)
CREATE USER IF NOT EXISTS 'backup_user'@'10.30.0.%'
  IDENTIFIED BY 'Ci$c0@UTCN123';

GRANT SELECT, LOCK TABLES, SHOW VIEW, RELOAD, REPLICATION CLIENT
  ON *.* TO 'backup_user'@'10.30.0.%';

FLUSH PRIVILEGES;

-- === Insert sample data ===
INSERT INTO employees (employee_id, first_name, last_name, department, building, email) VALUES
  ('EMP001', 'Admin', 'User', 'IT-Admin', 'B1', 'admin@utcnbogyou.local'),
  ('EMP002', 'Finance', 'User', 'Finance', 'B1', 'finance@utcnbogyou.local'),
  ('EMP003', 'HR', 'User', 'HR', 'B2', 'hr@utcnbogyou.local');
SQLEOF
```

## Database Verification

```bash
# Test local connection
mysql -u root -p'Ci$c0@UTCN123' -e "SHOW DATABASES;"
mysql -u root -p'Ci$c0@UTCN123' -e "SELECT * FROM utcnbogyou_db.employees;"

# Test remote connection from App-Server (10.20.0.10)
mysql -h 10.30.0.10 -u app_user -p'Ci$c0@UTCN123' -e "USE utcnbogyou_db; SELECT * FROM employees;"

# Verify bind address
ss -tlnp | grep 3306
# Should show: 10.30.0.10:3306
```

---

*HORUS — UTCNBOGYOU Enterprise Network — Section C: Server Infrastructure*
*DHCP + Relay · DNS · NTP · FTP (vsftpd) · Database (MariaDB)*
*Each phase contains ONLY its own commands*
*v21 Final — May 2026*
