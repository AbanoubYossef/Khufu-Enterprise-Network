# HORUS Project — UTCNBOGYOU Enterprise Network

# Section G2 — Palo Alto PA-VM (Perimeter Firewall)

> **Phase 35 — v21 Final — May 2026**
> **PAN-OS 11.2.5** — Access: https://10.40.0.70 — Login: admin / Ci$c0@UTCN123

---

## 35.1 — Initial Setup
- Management IP: 10.40.0.70, Hostname: PA-VM-HORUS, Domain: utcnbogyou.local

## 35.2/35.3 — Zones + Interfaces

| Interface | IP | Zone | Virtual Router |
|-----------|-----|------|---------------|
| ethernet1/1 | 10.0.101.2/30 | UNTRUST | default |
| ethernet1/2 | 192.168.100.1/24 | DMZ | default |
| ethernet1/3 | 10.0.103.1/30 | TRUST | default |
| ethernet1/4 | 10.0.102.2/30 | UNTRUST | default |
| tunnel.1 | 10.60.0.1/24 | VPN | default |
| tunnel.2 | 10.70.0.1/24 | VPN | default |

## 35.4 — Static Routes

| Name | Destination | Interface | Next Hop | Metric |
|------|------------|-----------|----------|--------|
| default-isp1 | 0.0.0.0/0 | ethernet1/1 | 10.0.101.1 | 10 |
| default-isp2 | 0.0.0.0/0 | ethernet1/4 | 10.0.102.1 | 20 |
| inside | 10.0.0.0/8 | ethernet1/3 | 10.0.103.2 | 10 |
| branch-egypt | 172.16.0.0/24 | tunnel.1 | None | 10 |
| branch-cloud9 | 10.255.99.0/24 | ethernet1/4 | 10.0.102.1 | 10 |
| remote-vpn-users | 10.70.0.0/24 | tunnel.2 | None | 10 |

## 35.5 — Security Policies (15 Granular Rules)

| # | Rule | From→To | Action |
|---|------|---------|--------|
| 1 | Allow-Internet-to-Web | UNTRUST→DMZ | Allow |
| 2 | Allow-Internet-to-Mail | UNTRUST→DMZ | Allow |
| 3 | Allow-Internet-to-Honeypot | UNTRUST→DMZ | Allow |
| 4 | Allow-DMZ-to-Inside | DMZ→TRUST | Allow |
| 5 | Allow-Inside-to-DMZ | TRUST→DMZ | Allow |
| 6 | Allow-Inside-to-Internet | TRUST→UNTRUST | Allow |
| 7 | Allow-DMZ-Syslog | DMZ→DMZ | Allow |
| 8 | Allow-DMZ-to-IDS | DMZ→TRUST | Allow |
| 9 | Allow-VPN-Branch-Egypt | VPN+TRUST↔VPN+TRUST | Allow |
| 10 | Allow-VPN-to-DMZ | VPN→DMZ | Allow |
| 11 | Allow-DMZ-to-Internet | DMZ→UNTRUST | Allow |
| 12 | Block-DMZ-to-DMZ | DMZ→DMZ | Deny |
| 13 | Allow-UNTRUST-Intrazone | UNTRUST→UNTRUST | Allow |
| 14 | Allow-Remote-VPN | VPN→any | Allow |
| 15 | Default-Deny | any→any | Deny |

> Plus implicit `intrazone-default` (allow) and `interzone-default` (deny).

All Allow rules: AV default, Anti-Spyware default, VP strict, URL default, File Blocking strict, WildFire default, FORWARD-TO-IDS logging.

## 35.6 — NAT Rules

| # | Name | Translation |
|---|------|-------------|
| 1 | NO-NAT-VPN | No translation (VPN exclusion) |
| 2 | Outbound-NAT | DIPP via eth1/1 (TRUST→UNTRUST) |
| 3 | Outbound-NAT-DMZ | DIPP via eth1/1 (DMZ→UNTRUST) |
| 4 | Web-NAT | DNAT → 192.168.100.10 (HTTP) |
| 5 | Mail-DNAT | DNAT → 192.168.100.20 (SMTP) |

## 35.7 — Threat Prevention

| Profile | Setting |
|---------|---------|
| Antivirus | default |
| Anti-Spyware | default |
| Vulnerability Protection | strict |
| URL Filtering | default |
| File Blocking | strict file blocking |
| WildFire Analysis | default |

## 35.7b — SSL Decryption (forward proxy, IDS-exempt)

| Rule | Match | Action |
|------|-------|--------|
| No-Decrypt-IDS | TRUST→[UNTRUST TRUST], src 10.40.0.10, ssl-forward-proxy | no-decrypt |

- Forward-trust CA `PA-VM-Forward-Trust-CA` provisioned (RSA). **Private key REDACTED — never commit.**

## 35.8 — Zone Protection Profiles

| Profile | Zone | SYN Flood | Recon |
|---------|------|-----------|-------|
| UNTRUST-PROTECT | UNTRUST | 1000/5000/10000 | Block all |
| DMZ-PROTECT | DMZ | 500/2000 | Alert |

## 35.9 — DoS Protection
- WEB-DOS-PROTECT: SYN 100/500, ICMP 50, UDP 100

## 35.10 — WildFire Sandbox
- Default profile, all apps/directions/file types, local heuristic mode

## 35.11 — Custom App-ID

| Application | Port | Purpose |
|-------------|------|---------|
| NEXUS-API | tcp/8000 | SOC ML API |
| GRAFANA-DASHBOARD | tcp/3000 | Monitoring |

## 35.12 — Log Forwarding to IDS
- IDS-Syslog → 10.40.0.10 UDP 514
- FORWARD-TO-IDS: traffic, threat, url, wildfire logs
- Applied to ALL rules

## 35.13 — IPsec VPN (Branch Egypt + Remote Access)

| Component | Branch Egypt | Remote Access |
|-----------|--------------|---------------|
| IKE Crypto | IKE-CRYPTO-BRANCH: AES-256-CBC, SHA256, DH14, 8hr | IKE-CRYPTO-REMOTE: AES-256-CBC, SHA256, DH14, 8hr |
| IPsec Crypto | IPSEC-CRYPTO-BRANCH: AES-256-GCM, DH14, 1hr | IPSEC-CRYPTO-REMOTE: AES-256-GCM, DH14, 1hr |
| Tunnel Interface | tunnel.1 — 10.60.0.1/24 — VPN zone | tunnel.2 — 10.70.0.1/24 — VPN zone |
| IKE Gateway | IKE-GW-BRANCH: IKEv2, eth1/4, peer 10.255.99.150, PSK, NAT-T | IKE-GW-REMOTE: IKEv2, eth1/1, peer 0.0.0.0 (dynamic), peer-id fqdn `remote-user.utcnbogyou.local`, local-id `vpn.utcnbogyou.local` |
| IPsec Tunnel | IPSEC-BRANCH-EGYPT: tunnel.1, Auto Key | IPSEC-REMOTE-ACCESS: tunnel.2, Auto Key |
| Static Route | 172.16.0.0/24 via tunnel.1 | 10.70.0.0/24 via tunnel.2 |
| Security Rule | Allow-VPN-Branch-Egypt + Allow-VPN-to-DMZ | Allow-Remote-VPN |
| NAT Exclusion | NO-NAT-VPN | — |

> **PSKs REDACTED** — never commit the pre-shared keys.

## 40.3 — Syslog to DMZ Log Collector (192.168.100.60 UDP 514)
## 40.4 — SNMPv3 (SNMP-MONITOR, SHA, AES)

---

*HORUS (UTCNBOGYOU) — Section G2: Palo Alto PA-VM*
*Phase 35 — v21 Final — May 2026*
