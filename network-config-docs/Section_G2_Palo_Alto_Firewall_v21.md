# HORUS Project — UTCNBOGYOU Enterprise Network
> *An AI-Powered Enterprise Network Architecture with Protocol-Level Micro-Segmentation and XGBoost-Based Intrusion Detection*

---

# Section G2 — Palo Alto PA-VM (Perimeter Firewall)

> **Phase 35 — Zones, Interfaces, Security Policies, NAT, Threat Prevention, Zone Protection, IPsec VPN, SSL Decryption**
> Dual-vendor defense-in-depth: PA-VM handles the perimeter, the internal IOS zone-based firewall (IntFW) handles the interior.
>
> **Verified against the live `show running` / `configure` output — PAN-OS 11.2.5, hostname `PA-VM-HORUS`, mgmt `10.40.0.70`.**
> **Secrets (IKE pre-shared keys, forward-trust CA private key) are REDACTED in this document — never commit them.**

---

# Phase 35 — Palo Alto PA-VM (Perimeter Firewall)

## 35.1 — Initial Setup (via console)

```
set deviceconfig system hostname PA-VM-HORUS
set deviceconfig system ip-address 10.40.0.70 netmask 255.255.255.0 default-gateway 10.40.0.252
set deviceconfig system domain utcnbogyou.local
set deviceconfig system dns-setting servers primary 10.20.0.20
set deviceconfig system timezone US/Pacific
! Management-plane hardening
set deviceconfig system service disable-telnet yes
set deviceconfig system service disable-http yes
set deviceconfig setting config rematch yes
set deviceconfig setting management hostname-type-in-syslog FQDN
commit
```

> After commit, access the Web GUI: https://10.40.0.70 — PAN-OS 11.2.5.

## 35.2 — Zones

| Zone | Interface(s) | Trust Level |
|------|--------------|-------------|
| UNTRUST | ethernet1/1, ethernet1/4 | Untrusted (dual ISP) |
| DMZ | ethernet1/2 | Semi-trusted (public services) |
| TRUST | ethernet1/3 | Trusted (to IntFW / interior) |
| VPN | tunnel.1, tunnel.2 | VPN (branch + remote access) |
| MGMT | mgmt | Management |

```
set zone UNTRUST network layer3 [ ethernet1/1 ethernet1/4 ]
set zone UNTRUST network zone-protection-profile UNTRUST-PROTECT
set zone DMZ network layer3 ethernet1/2
set zone DMZ network zone-protection-profile DMZ-PROTECT
set zone TRUST network layer3 ethernet1/3
set zone VPN network layer3 [ tunnel.1 tunnel.2 ]
```

## 35.3 — Interfaces

| Interface | IP | Zone | Notes |
|-----------|-----|------|-------|
| ethernet1/1 | 10.0.101.2/30 | UNTRUST | ISP-1 uplink + outbound NAT egress |
| ethernet1/2 | 192.168.100.1/24 | DMZ | DMZ servers' default gateway |
| ethernet1/3 | 10.0.103.1/30 | TRUST | P2P link to IntFW (10.0.103.2) |
| ethernet1/4 | 10.0.102.2/30 | UNTRUST | ISP-2 uplink + branch IKE local |
| tunnel.1 | 10.60.0.1/24 | VPN | IPsec to Branch Egypt |
| tunnel.2 | 10.70.0.1/24 | VPN | Remote-access VPN pool |

```
set network interface ethernet ethernet1/1 layer3 ip 10.0.101.2/30
set network interface ethernet ethernet1/1 layer3 interface-management-profile Allow-Ping
set network interface ethernet ethernet1/2 layer3 ip 192.168.100.1/24
set network interface ethernet ethernet1/2 layer3 interface-management-profile Allow-Ping
set network interface ethernet ethernet1/3 layer3 ip 10.0.103.1/30
set network interface ethernet ethernet1/3 layer3 interface-management-profile Allow-Ping
set network interface ethernet ethernet1/4 layer3 ip 10.0.102.2/30
set network interface ethernet ethernet1/4 layer3 interface-management-profile Allow-Ping
set network interface tunnel units tunnel.1 ip 10.60.0.1/24 comment "IPsec VPN to Branch Egypt"
set network interface tunnel units tunnel.2 ip 10.70.0.1/24 comment "Remote Access VPN"
set network profiles interface-management-profile Allow-Ping ping yes
```

## 35.4 — Virtual Router + Static Routes

| Name | Destination | Interface | Next Hop | Metric |
|------|-------------|-----------|----------|--------|
| default-isp1 | 0.0.0.0/0 | ethernet1/1 | 10.0.101.1 | 10 |
| default-isp2 | 0.0.0.0/0 | ethernet1/4 | 10.0.102.1 | 20 |
| inside | 10.0.0.0/8 | ethernet1/3 | 10.0.103.2 | (to IntFW) |
| branch-egypt | 172.16.0.0/24 | tunnel.1 | — | 10 |
| branch-cloud9 | 10.255.99.0/24 | ethernet1/4 | 10.0.102.1 | 10 |
| remote-vpn-users | 10.70.0.0/24 | tunnel.2 | — | 10 |

```
set network virtual-router default interface [ ethernet1/1 ethernet1/2 ethernet1/3 ethernet1/4 tunnel.1 tunnel.2 ]
set network virtual-router default routing-table ip static-route default-isp1 destination 0.0.0.0/0 interface ethernet1/1 nexthop ip-address 10.0.101.1 metric 10
set network virtual-router default routing-table ip static-route default-isp2 destination 0.0.0.0/0 interface ethernet1/4 nexthop ip-address 10.0.102.1 metric 20
set network virtual-router default routing-table ip static-route inside destination 10.0.0.0/8 interface ethernet1/3 nexthop ip-address 10.0.103.2
set network virtual-router default routing-table ip static-route branch-egypt destination 172.16.0.0/24 interface tunnel.1 metric 10
set network virtual-router default routing-table ip static-route branch-cloud9 destination 10.255.99.0/24 interface ethernet1/4 nexthop ip-address 10.0.102.1 metric 10
set network virtual-router default routing-table ip static-route remote-vpn-users destination 10.70.0.0/24 interface tunnel.2 metric 10
```

## 35.5 — Address Objects

```
set address Web-Server         ip-netmask 192.168.100.10/32
set address Mail-Server        ip-netmask 192.168.100.20/32
set address VPN-Server         ip-netmask 192.168.100.30/32
set address Honeypot           ip-netmask 192.168.100.50/32
set address DMZ-Log-Collector  ip-netmask 192.168.100.60/32
set address DMZ-Subnet         ip-netmask 192.168.100.0/24
set address Internal-Networks  ip-netmask 10.0.0.0/8
set address IDS-Server         ip-netmask 10.40.0.10/32
set address Branch-Egypt-LAN   ip-netmask 172.16.0.0/24
```

## 35.6 — Security Policies (15 rules, evaluated top-down)

| # | Rule | From → To | Src → Dst | App / Svc | Action |
|---|------|-----------|-----------|-----------|--------|
| 1 | Allow-Internet-to-Web | UNTRUST→DMZ | any → Web-Server | web-browsing (80/8080) | Allow |
| 2 | Allow-Internet-to-Mail | UNTRUST→DMZ | any → Mail-Server | smtp (25/465/587) | Allow |
| 3 | Allow-Internet-to-Honeypot | UNTRUST→DMZ | any → Honeypot | any / app-default | Allow |
| 4 | Allow-DMZ-to-Inside | DMZ→TRUST | DMZ-Subnet → Internal-Networks | any / app-default | Allow |
| 5 | Allow-Inside-to-DMZ | TRUST→DMZ | Internal-Networks → DMZ-Subnet | any / app-default | Allow |
| 6 | Allow-Inside-to-Internet | TRUST→UNTRUST | Internal-Networks → any | any / app-default | Allow |
| 7 | Allow-DMZ-Syslog | DMZ→DMZ | DMZ-Subnet → DMZ-Log-Collector | syslog | Allow |
| 8 | Allow-DMZ-to-IDS | DMZ→TRUST | DMZ-Subnet → IDS-Server | syslog | Allow |
| 9 | Allow-VPN-Branch-Egypt | [TRUST VPN]→[TRUST VPN] | any → any | any | Allow |
| 10 | Allow-VPN-to-DMZ | VPN→DMZ | any → any | any | Allow |
| 11 | Allow-DMZ-to-Internet | DMZ→UNTRUST | DMZ-Subnet → any | any | Allow |
| 12 | **Block-DMZ-to-DMZ** | DMZ→DMZ | any → any | any | **Deny** |
| 13 | Allow-UNTRUST-Intrazone | UNTRUST→UNTRUST | any → any | any | Allow |
| 14 | Allow-Remote-VPN | VPN→any | any → any | any | Allow |
| 15 | **Default-Deny** | any→any | any → any | any | **Deny** |

> Plus the implicit `intrazone-default` (allow) and `interzone-default` (deny).
> **Rule 12 (Block-DMZ-to-DMZ)** is the perimeter half of the DMZ lateral-movement defence; the
> DMZ switch's isolated private VLAN (Section G3) enforces the same boundary at Layer 2.
> Rule 7 (Allow-DMZ-Syslog) sits *above* it so DMZ hosts can still reach the log collector.

```
set rulebase security rules Allow-Internet-to-Web from UNTRUST to DMZ source any destination Web-Server application web-browsing service service-http action allow
set rulebase security rules Allow-Internet-to-Mail from UNTRUST to DMZ source any destination Mail-Server application smtp service application-default action allow
set rulebase security rules Allow-Internet-to-Honeypot from UNTRUST to DMZ source any destination Honeypot application any service application-default action allow
set rulebase security rules Allow-DMZ-to-Inside from DMZ to TRUST source DMZ-Subnet destination Internal-Networks application any service application-default action allow
set rulebase security rules Allow-Inside-to-DMZ from TRUST to DMZ source Internal-Networks destination DMZ-Subnet application any service application-default action allow
set rulebase security rules Allow-Inside-to-Internet from TRUST to UNTRUST source Internal-Networks destination any application any service application-default action allow
set rulebase security rules Allow-DMZ-Syslog from DMZ to DMZ source DMZ-Subnet destination DMZ-Log-Collector application syslog service application-default action allow
set rulebase security rules Allow-DMZ-to-IDS from DMZ to TRUST source DMZ-Subnet destination IDS-Server application syslog service application-default action allow
set rulebase security rules Allow-VPN-Branch-Egypt from [ TRUST VPN ] to [ TRUST VPN ] source any destination any application any service any action allow
set rulebase security rules Allow-VPN-to-DMZ from VPN to DMZ source any destination any application any service any action allow
set rulebase security rules Allow-DMZ-to-Internet from DMZ to UNTRUST source 192.168.100.0/24 destination any application any service any action allow
set rulebase security rules Block-DMZ-to-DMZ from DMZ to DMZ source any destination any application any service any action deny
set rulebase security rules Allow-UNTRUST-Intrazone from UNTRUST to UNTRUST source any destination any application any service any action allow
set rulebase security rules Allow-Remote-VPN from VPN to any source any destination any application any service any action allow
set rulebase security rules Default-Deny from any to any source any destination any application any service any action deny
```

> **Profiles on every Allow rule:** URL-filtering `default`, virus `default`, spyware `default`,
> vulnerability `strict`, file-blocking `strict file blocking`, wildfire-analysis `default`.
> **Logging on every rule:** `log-start yes`, `log-end yes`, `log-setting FORWARD-TO-IDS`.

## 35.7 — NAT Policies (5 rules)

| # | Name | From → To | Match | Translation |
|---|------|-----------|-------|-------------|
| 1 | NO-NAT-VPN | TRUST→VPN | Internal-Networks → Branch-Egypt-LAN | none (VPN exclusion) |
| 2 | Outbound-NAT | TRUST→UNTRUST | 10.0.0.0/8 → any | DIPP via eth1/1 (10.0.101.2) |
| 3 | Outbound-NAT-DMZ | DMZ→UNTRUST | 192.168.100.0/24 → any | DIPP via eth1/1 (10.0.101.2) |
| 4 | Web-NAT | UNTRUST→UNTRUST | any → 10.0.101.2 (HTTP) | DNAT → 192.168.100.10 |
| 5 | Mail-DNAT | UNTRUST→UNTRUST | any → 10.0.101.2 (SMTP) | DNAT → 192.168.100.20 |

```
set rulebase nat rules NO-NAT-VPN from TRUST to VPN source Internal-Networks destination Branch-Egypt-LAN service any
set rulebase nat rules Outbound-NAT from TRUST to UNTRUST source 10.0.0.0/8 destination any service any source-translation dynamic-ip-and-port interface-address interface ethernet1/1 ip 10.0.101.2/30
set rulebase nat rules Outbound-NAT-DMZ from DMZ to UNTRUST source 192.168.100.0/24 destination any service any source-translation dynamic-ip-and-port interface-address interface ethernet1/1 ip 10.0.101.2/30
set rulebase nat rules Web-NAT from UNTRUST to UNTRUST source any destination 10.0.101.2 service service-http destination-translation translated-address 192.168.100.10
set rulebase nat rules Mail-DNAT from UNTRUST to UNTRUST source any destination 10.0.101.2 service service-smtp destination-translation translated-address 192.168.100.20
```

```
set service service-smtp protocol tcp port 25
set service service-udp-51820 protocol udp port 51820
```

## 35.8 — Threat Prevention

| Profile | Setting |
|---------|---------|
| Antivirus | default |
| Anti-Spyware | default |
| Vulnerability Protection | strict |
| URL Filtering | default |
| File Blocking | strict file blocking |
| WildFire Analysis | default |

> Applied via `profile-setting profiles ...` on all Allow rules (see 35.6).

## 35.9 — SSL Decryption (forward proxy, IDS-exempt)

> A forward-trust CA is provisioned for SSL forward-proxy, but the **only active decryption rule
> exempts the IDS sensor (10.40.0.10)** so its sniffed/mirrored TLS is never re-encrypted by the FW.

```
! Forward-trust CA (certificate body kept on-box; PRIVATE KEY REDACTED — do not commit)
set shared certificate PA-VM-Forward-Trust-CA ca yes
set shared certificate PA-VM-Forward-Trust-CA common-name PA-VM-Forward-Trust-CA
set shared certificate PA-VM-Forward-Trust-CA algorithm RSA
!   public-key  <REDACTED>
!   private-key <REDACTED>
set shared ssl-decrypt forward-trust-certificate rsa PA-VM-Forward-Trust-CA

set rulebase decryption rules No-Decrypt-IDS from TRUST to [ UNTRUST TRUST ] source 10.40.0.10 destination any action no-decrypt type ssl-forward-proxy
```

## 35.10 — Zone Protection Profiles

| Profile | Zone | TCP-SYN (alarm/activate/max) | UDP | ICMP | Recon |
|---------|------|------------------------------|-----|------|-------|
| UNTRUST-PROTECT | UNTRUST | 1000 / 5000 / 10000 | 1000 / 5000 / 40000 | 500 / 1000 / 4000 | scan block |
| DMZ-PROTECT | DMZ | 500 / 2000 / 40000 | off | off | scan alert |

```
set network profiles zone-protection-profile UNTRUST-PROTECT flood tcp-syn enable yes red alarm-rate 1000 activate-rate 5000 maximal-rate 10000
set network profiles zone-protection-profile UNTRUST-PROTECT flood udp enable yes red alarm-rate 1000 activate-rate 5000 maximal-rate 40000
set network profiles zone-protection-profile UNTRUST-PROTECT flood icmp enable yes red alarm-rate 500 activate-rate 1000 maximal-rate 4000
set network profiles zone-protection-profile UNTRUST-PROTECT scan 8001 action block interval 2 threshold 100
set network profiles zone-protection-profile UNTRUST-PROTECT scan 8002 action block interval 10 threshold 100
set network profiles zone-protection-profile UNTRUST-PROTECT scan 8003 action block interval 2 threshold 100
set network profiles zone-protection-profile UNTRUST-PROTECT scan 8006 action block interval 2 threshold 4
set network profiles zone-protection-profile DMZ-PROTECT flood tcp-syn enable yes red alarm-rate 500 activate-rate 2000 maximal-rate 40000
set network profiles zone-protection-profile DMZ-PROTECT scan 8001 action alert interval 2 threshold 100
set network profiles zone-protection-profile DMZ-PROTECT scan 8002 action alert interval 10 threshold 100
```

> **Zone Protection vs CoPP:** Zone Protection runs on the PA-VM dataplane and stops floods
> before they enter the network; CoPP runs on the switch CPU and protects the switch control plane.

## 35.11 — DoS Protection Profile

```
set profiles dos-protection WEB-DOS-PROTECT type classified
set profiles dos-protection WEB-DOS-PROTECT flood tcp-syn enable yes red activate-rate 100 maximal-rate 500 alarm-rate 10000
set profiles dos-protection WEB-DOS-PROTECT flood udp enable yes red activate-rate 100 maximal-rate 40000 alarm-rate 10000
set profiles dos-protection WEB-DOS-PROTECT flood icmp enable yes red activate-rate 50 maximal-rate 40000 alarm-rate 10000
```

## 35.12 — Custom App-ID for Internal Services

| Application | Port | Category / Subcategory | Risk |
|-------------|------|------------------------|------|
| NEXUS-API | tcp/8000 | business-systems / management (browser-based) | 1 |
| GRAFANA-DASHBOARD | tcp/3000 | business-systems / management (browser-based) | 1 |

```
set application NEXUS-API category business-systems subcategory management technology browser-based risk 1 default port tcp/8000
set application GRAFANA-DASHBOARD category business-systems subcategory management technology browser-based risk 1 default port tcp/3000
```

## 35.13 — Log Forwarding to IDS (NEXUS SOC Correlation)

```
set shared log-settings syslog IDS-Syslog server IDS server 10.40.0.10 transport UDP port 514 format BSD facility LOG_USER
```

> **FORWARD-TO-IDS** is set as the `log-setting` on **every** security rule (35.6). PA-VM traffic/threat
> logs arrive at the IDS (10.40.0.10) via syslog, are ingested into Loki, and Grafana correlates PA-VM
> threat detections with NEXUS ML predictions — agreement on a source IP raises confidence.

## 35.14 — IPsec VPN (Branch Egypt + Remote Access)

| Component | Branch Egypt | Remote Access |
|-----------|--------------|---------------|
| IKE Crypto | IKE-CRYPTO-BRANCH: AES-256-CBC, SHA256, DH14, 8 hr | IKE-CRYPTO-REMOTE: AES-256-CBC, SHA256, DH14, 8 hr |
| IPsec Crypto | IPSEC-CRYPTO-BRANCH: AES-256-GCM, DH14, 1 hr | IPSEC-CRYPTO-REMOTE: AES-256-GCM, DH14, 1 hr |
| IKE Gateway | IKE-GW-BRANCH: IKEv2, local eth1/4 (10.0.102.2), peer 10.255.99.150, NAT-T, DPD | IKE-GW-REMOTE: IKEv2, local eth1/1, peer 0.0.0.0 (dynamic), peer-id fqdn `remote-user.utcnbogyou.local`, local-id `vpn.utcnbogyou.local` |
| Tunnel | IPSEC-BRANCH-EGYPT → tunnel.1 (10.60.0.1/24) | IPSEC-REMOTE-ACCESS → tunnel.2 (10.70.0.1/24) |
| Proxy-ID | 0.0.0.0/0 ↔ 0.0.0.0/0, protocol any | 0.0.0.0/0 ↔ 0.0.0.0/0, protocol any |

```
set network ike crypto-profiles ike-crypto-profiles IKE-CRYPTO-BRANCH encryption aes-256-cbc hash sha256 dh-group group14 lifetime hours 8
set network ike crypto-profiles ipsec-crypto-profiles IPSEC-CRYPTO-BRANCH esp encryption aes-256-gcm esp authentication none dh-group group14 lifetime hours 1
set network ike crypto-profiles ike-crypto-profiles IKE-CRYPTO-REMOTE encryption aes-256-cbc hash sha256 dh-group group14 lifetime hours 8
set network ike crypto-profiles ipsec-crypto-profiles IPSEC-CRYPTO-REMOTE esp encryption aes-256-gcm esp authentication none dh-group group14 lifetime hours 1

! IKE pre-shared keys REDACTED — do not commit
set network ike gateway IKE-GW-BRANCH protocol version ikev2 ike-crypto-profile IKE-CRYPTO-BRANCH
set network ike gateway IKE-GW-BRANCH local-address interface ethernet1/4 ip 10.0.102.2/30
set network ike gateway IKE-GW-BRANCH peer-address ip 10.255.99.150
set network ike gateway IKE-GW-BRANCH authentication pre-shared-key key <REDACTED>
set network ike gateway IKE-GW-BRANCH protocol-common nat-traversal enable yes

set network ike gateway IKE-GW-REMOTE protocol version ikev2 ike-crypto-profile IKE-CRYPTO-REMOTE
set network ike gateway IKE-GW-REMOTE local-address interface ethernet1/1
set network ike gateway IKE-GW-REMOTE peer-address ip 0.0.0.0
set network ike gateway IKE-GW-REMOTE peer-id type fqdn id remote-user.utcnbogyou.local
set network ike gateway IKE-GW-REMOTE local-id type fqdn id vpn.utcnbogyou.local
set network ike gateway IKE-GW-REMOTE authentication pre-shared-key key <REDACTED>
set network ike gateway IKE-GW-REMOTE protocol-common nat-traversal enable yes

set network tunnel ipsec IPSEC-BRANCH-EGYPT tunnel-interface tunnel.1 auto-key ike-gateway IKE-GW-BRANCH ipsec-crypto-profile IPSEC-CRYPTO-BRANCH
set network tunnel ipsec IPSEC-BRANCH-EGYPT auto-key proxy-id BRANCH-TRAFFIC local 0.0.0.0/0 remote 0.0.0.0/0 protocol any
set network tunnel ipsec IPSEC-REMOTE-ACCESS tunnel-interface tunnel.2 auto-key ike-gateway IKE-GW-REMOTE ipsec-crypto-profile IPSEC-CRYPTO-REMOTE
set network tunnel ipsec IPSEC-REMOTE-ACCESS auto-key proxy-id REMOTE-USERS local 0.0.0.0/0 remote 0.0.0.0/0 protocol any
commit
```

---

## Verification quick-reference (live commands)

```
show system info                  ! hostname PA-VM-HORUS, sw-version 11.2.5, mgmt 10.40.0.70
show interface all                ! eth1/1-1/4 up; tunnel.1/.2 in VPN zone
show routing route                ! default via 10.0.101.1 (m10) + 10.0.102.1 (m20); inside via 10.0.103.2
show running security-policy      ! 15 rules + intrazone/interzone defaults
show running nat-policy           ! NO-NAT-VPN, Outbound-NAT(-DMZ), Web-NAT, Mail-DNAT
show running decryption-policy    ! No-Decrypt-IDS (source 10.40.0.10, no-decrypt)
show session all                  ! ipsec-esp tunnels ACTIVE (branch + remote)
```

---

*HORUS (UTCNBOGYOU) — Section G2: Palo Alto PA-VM (Perimeter Firewall)*
*Phase 35 — verified against live PAN-OS 11.2.5 config — June 2026*
