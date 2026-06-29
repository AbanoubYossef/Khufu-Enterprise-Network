# HORUS Project — UTCNBOGYOU Enterprise Network
> *An AI-Powered Enterprise Network Architecture with Protocol-Level Micro-Segmentation and XGBoost-Based Intrusion Detection*

---

# Section G3 — DMZ Switch + DMZ Servers

> **Phases 36-37 — PVLANs, Web Server (NGINX+Fail2Ban), Mail Gateway (Postfix+ClamAV), Honeypot, Log Collector**
> **NOTE (v21+, 2026-06-21):** The standalone DMZ WireGuard VPN server is DECOMMISSIONED — VPN is now terminated on the Palo Alto PA-VM (tunnel.1, 10.60.0.0/24 = VLAN 61). DMZ = FOUR servers: Web (.10), Mail (.20), Honeypot (.50, on e1/0), Log Collector (.60). PVLAN isolation is OPERATIONAL and verified.

---

# Phase 36 — DMZ Switch (DMZ-SW-1)

> **This phase ONLY:** PVLAN config, server ports (isolated), firewall ports (promiscuous), blackhole.

### DMZ-SW-1

```
conf t
hostname DMZ-SW-1
vtp mode transparent
vlan 100
 name DMZ-Primary
 private-vlan primary
vlan 101
 name DMZ-Isolated
 private-vlan isolated
vlan 100
 private-vlan association 101
vlan 999
 name Blackhole
interface e0/0
 description PA-VM-DMZ-Interface
 switchport mode private-vlan promiscuous
 switchport private-vlan mapping 100 101
interface e0/1
 description UNUSED-BLACKHOLE-was-FTDv-OUTSIDE
 switchport access vlan 999
 switchport mode access
 shutdown
interface e0/2
 description Web-Server_192.168.100.10
 switchport mode private-vlan host
 switchport private-vlan host-association 100 101
 spanning-tree portfast edge
 spanning-tree bpduguard enable
interface e0/3
 description Mail-Gateway_192.168.100.20
 switchport mode private-vlan host
 switchport private-vlan host-association 100 101
 spanning-tree portfast edge
 spanning-tree bpduguard enable
interface e1/0
 description Honeypot_192.168.100.50
 switchport mode private-vlan host
 switchport private-vlan host-association 100 101
 spanning-tree portfast edge
 spanning-tree bpduguard enable
interface e1/1
 description DMZ-Log-Collector_192.168.100.60
 switchport mode private-vlan host
 switchport private-vlan host-association 100 101
 spanning-tree portfast edge
 spanning-tree bpduguard enable
interface range e1/2-3, e2/0-3, e3/0-3
 description UNUSED-BLACKHOLE
 switchport access vlan 999
 switchport mode access
 shutdown
 no cdp enable
 no lldp transmit
 no lldp receive
spanning-tree mode rapid-pvst
no ip http server
no ip http secure-server
service password-encryption
username UTCNBOGYOU privilege 15 secret Ci$c0@UTCN123
ip ssh version 2
line con 0
 exec-timeout 0 0
 logging synchronous
line vty 0 4
 exec-timeout 5 0
 login local
 transport input ssh
banner motd ^C
  AUTHORIZED ACCESS ONLY - UTCNBOGYOU DMZ
^C
end
```

### DMZ-SW-1 Verification

```
show vlan private-vlan
show interfaces status
```


### DMZ-SW-1 — L2 Security Hardening (Sections A+D+F)

> Same hardening as campus AccSW switches, adapted for DMZ.
> Ensures consistency across all HORUS L2 switches.

```
conf t
! === Section A — SSH Key Generation ===
no ip domain-lookup
ip domain-name utcnbogyou.local
crypto key generate rsa modulus 2048

! === Section D Phase 16 — errdisable + login protection ===
errdisable recovery cause bpduguard
errdisable recovery cause psecure-violation
errdisable recovery interval 300
login block-for 120 attempts 3 within 60

! === Section D Phase 17 — DTP Disable (all ports) ===
interface range e0/0-3, e1/0-3, e2/0-3, e3/0-3
 switchport nonegotiate

! === Section D Phase 18 — Port Security (server host ports) ===
! Maximum 1 MAC per server (each DMZ server has exactly 1 NIC)
interface e0/2
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security aging time 30
 switchport port-security aging type inactivity

interface e0/3
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security aging time 30
 switchport port-security aging type inactivity

interface e1/0
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security aging time 30
 switchport port-security aging type inactivity

interface e1/1
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security aging time 30
 switchport port-security aging type inactivity

! === Section D Phase 19 — CDP/LLDP on host ports ===
interface range e0/2-3, e1/0-1
 no cdp enable
 no lldp transmit
 no lldp receive

! === Section F — Syslog to DMZ Log Collector ===
logging host 192.168.100.60
logging trap informational
logging source-interface vlan 100

! === Section F — NTP (sync via PA-VM gateway) ===
ntp server 192.168.100.1
end
```

> **DMZ-SW-1 Hardening Checklist — Consistency with Campus:**
>
> | Feature | Campus AccSW | DMZ-SW-1 | Match? |
> |---------|-------------|----------|--------|
> | VTP mode | client | transparent | ✅ (DMZ is standalone) |
> | STP mode | rapid-pvst | rapid-pvst | ✅ |
> | Portfast + BPDU guard | All access ports | All host ports | ✅ |
> | errdisable recovery | bpduguard + psecure | bpduguard + psecure | ✅ |
> | login block-for | 120 / 3 / 60 | 120 / 3 / 60 | ✅ |
> | DTP disable | All ports | All ports | ✅ |
> | Port security | max 2, restrict | max 1, restrict | ✅ (1 MAC per server) |
> | CDP/LLDP disabled | Access ports | Host ports | ✅ |
> | SSH v2 + RSA 2048 | Yes | Yes | ✅ |
> | Syslog | → IDS (10.40.0.10) | → DMZ Log Collector (192.168.100.60) | ✅ (zone-appropriate) |
> | NTP | → CoreSW1 (10.255.0.1) | → PA-VM (192.168.100.1) | ✅ (zone-appropriate) |
> | DHCP snooping | Enabled on AccSW | Skipped (static IPs only) | ✅ |
> | DAI | Enabled on DistSW | Not applicable (no ARP relay) | ✅ |
> | SNMP | → IDS (10.40.0.10) | Skipped (L2 only, syslog sufficient) | ✅ |
---

# Phase 37 — DMZ Servers (Alpine VMs)

> **This phase ONLY:** Network config + service install for each DMZ server.
> All servers gateway: 192.168.100.1 (PA-VM DMZ interface).

### Web Server — 192.168.100.10

```bash
cat > /etc/network/interfaces << 'EOF'
auto lo
iface lo inet loopback
auto eth0
iface eth0 inet static
  address 192.168.100.10
  netmask 255.255.255.0
  gateway 192.168.100.1
EOF
echo "nameserver 10.20.0.20" > /etc/resolv.conf
rc-service networking restart
apk update && apk add nginx
mkdir -p /etc/nginx/ssl
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/ssl/server.key -out /etc/nginx/ssl/server.crt -subj "/CN=webserver.utcnbogyou.local"
mkdir -p /var/www/html
echo "<h1>UTCNBOGYOU Web Server</h1><p>DMZ Zone - 192.168.100.10</p>" > /var/www/html/index.html
rc-update add nginx default
rc-service nginx start

# Install Fail2Ban (auto-ban brute-force IPs)
apk add fail2ban
cat > /etc/fail2ban/jail.local << 'EOF'
[DEFAULT]
bantime = 3600
findtime = 600
maxretry = 5
banaction = iptables-multiport

[nginx-http-auth]
enabled = true
port = http,https
filter = nginx-http-auth
logpath = /var/log/nginx/error.log

[sshd]
enabled = true
port = ssh
logpath = /var/log/messages
EOF
rc-update add fail2ban default
rc-service fail2ban start

# Force HTTP to HTTPS redirect
cat > /etc/nginx/http.d/redirect.conf << 'EOF'
server {
    listen 80;
    server_name _;
    return 301 https://$host$request_uri;
}
EOF
rc-service nginx restart

# === ModSecurity WAF (OWASP Core Rule Set) ===
apk add nginx-mod-http-modsecurity

# Download OWASP Core Rule Set
mkdir -p /etc/nginx/modsecurity
cd /etc/nginx/modsecurity
wget https://github.com/coreruleset/coreruleset/archive/refs/tags/v4.0.0.tar.gz
tar xzf v4.0.0.tar.gz
cp coreruleset-4.0.0/crs-setup.conf.example crs-setup.conf
cp coreruleset-4.0.0/rules/*.conf /etc/nginx/modsecurity/rules/

# ModSecurity config
cat > /etc/nginx/modsecurity/modsecurity.conf << 'EOF'
SecRuleEngine On
SecRequestBodyAccess On
SecResponseBodyAccess Off
SecRequestBodyLimit 13107200
SecRequestBodyNoFilesLimit 131072
SecAuditEngine RelevantOnly
SecAuditLogRelevantStatus "^(?:5|4(?!04))"
SecAuditLogType Serial
SecAuditLog /var/log/nginx/modsec_audit.log
Include /etc/nginx/modsecurity/crs-setup.conf
Include /etc/nginx/modsecurity/rules/*.conf
EOF

# Enable ModSecurity in NGINX
cat > /etc/nginx/http.d/default.conf << 'EOF'
server {
    listen 443 ssl;
    server_name webserver.utcnbogyou.local;
    ssl_certificate /etc/nginx/ssl/server.crt;
    ssl_certificate_key /etc/nginx/ssl/server.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    # ModSecurity WAF
    modsecurity on;
    modsecurity_rules_file /etc/nginx/modsecurity/modsecurity.conf;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header Content-Security-Policy "default-src 'self'" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF
rc-service nginx restart

# === Reverse Proxy for DMZ services ===
cat > /etc/nginx/http.d/reverse-proxy.conf << 'EOF'
# Reverse proxy: all DMZ services behind one IP
server {
    listen 8443 ssl;
    server_name dmz.utcnbogyou.local;
    ssl_certificate /etc/nginx/ssl/server.crt;
    ssl_certificate_key /etc/nginx/ssl/server.key;

    # Proxy to Mail Gateway admin
    location /mail/ {
        proxy_pass http://192.168.100.20:80/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # Proxy to VPN status
    location /vpn/ {
        proxy_pass http://192.168.100.30:80/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
EOF
rc-service nginx restart

# === SSH Hardening (all DMZ servers) ===
apk add openssh
cat > /etc/ssh/sshd_config << 'EOF'
Port 22
Protocol 2
PermitRootLogin prohibit-password
PubkeyAuthentication yes
PasswordAuthentication no
PermitEmptyPasswords no
MaxAuthTries 3
MaxSessions 2
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2
X11Forwarding no
AllowTcpForwarding no
Banner /etc/ssh/banner
EOF
echo "AUTHORIZED ACCESS ONLY - HORUS DMZ" > /etc/ssh/banner

# Generate SSH host key and add admin key
ssh-keygen -A
mkdir -p /root/.ssh
chmod 700 /root/.ssh
# Add your public key here:
# echo "ssh-rsa AAAA... admin@horus" > /root/.ssh/authorized_keys
rc-update add sshd default
rc-service sshd restart

# === Prometheus node_exporter ===
wget https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz
tar xzf node_exporter-1.7.0.linux-amd64.tar.gz
cp node_exporter-1.7.0.linux-amd64/node_exporter /usr/local/bin/
cat > /etc/init.d/node_exporter << 'INITEOF'
#!/sbin/openrc-run
command="/usr/local/bin/node_exporter"
command_background=true
pidfile="/run/node_exporter.pid"
depend() { need net }
INITEOF
chmod +x /etc/init.d/node_exporter
rc-update add node_exporter default
rc-service node_exporter start
# Accessible at http://192.168.100.10:9100/metrics
```

### Mail Gateway — 192.168.100.20

```bash
cat > /etc/network/interfaces << 'EOF'
auto lo
iface lo inet loopback
auto eth0
iface eth0 inet static
  address 192.168.100.20
  netmask 255.255.255.0
  gateway 192.168.100.1
EOF
echo "nameserver 10.20.0.20" > /etc/resolv.conf
rc-service networking restart
apk update && apk add postfix
cat >> /etc/postfix/main.cf << 'EOF'
myhostname = mailgw.utcnbogyou.local
mydomain = utcnbogyou.local
myorigin = $mydomain
inet_interfaces = all
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
mynetworks = 192.168.100.0/24, 10.0.0.0/8
relayhost =
smtpd_banner = UTCNBOGYOU Mail Gateway
smtpd_recipient_restrictions = permit_mynetworks, reject_unauth_destination
EOF
rc-update add postfix default
rc-service postfix start

# Install ClamAV for email attachment scanning
apk add clamav clamav-libunrar
freshclam
rc-update add clamd default
rc-service clamd start

# Add content filter to Postfix
cat >> /etc/postfix/main.cf << 'EOF'
# ClamAV content filter
content_filter = scan:127.0.0.1:10025
receive_override_options = no_address_mappings
EOF

# Install Fail2Ban for SMTP brute-force protection
apk add fail2ban
cat >> /etc/fail2ban/jail.local << 'EOF'
[postfix]
enabled = true
port = smtp,465,587
filter = postfix
logpath = /var/log/mail.log
maxretry = 5
bantime = 3600
EOF
rc-update add fail2ban default
rc-service fail2ban start

# === SPF + DKIM + DMARC (Email Authentication) ===
apk add opendkim opendkim-utils

# Generate DKIM key pair
mkdir -p /etc/opendkim/keys/utcnbogyou.local
opendkim-genkey -D /etc/opendkim/keys/utcnbogyou.local -d utcnbogyou.local -s mail
chown -R opendkim:opendkim /etc/opendkim

# OpenDKIM config
cat > /etc/opendkim/opendkim.conf << 'EOF'
Syslog yes
Domain utcnbogyou.local
KeyFile /etc/opendkim/keys/utcnbogyou.local/mail.private
Selector mail
Socket inet:8891@localhost
Canonicalization relaxed/simple
Mode sv
EOF

# Add DKIM milter to Postfix
cat >> /etc/postfix/main.cf << 'EOF'
# DKIM signing
milter_default_action = accept
milter_protocol = 6
smtpd_milters = inet:localhost:8891
non_smtpd_milters = inet:localhost:8891

# STARTTLS encryption
smtpd_tls_cert_file = /etc/ssl/certs/mail.crt
smtpd_tls_key_file = /etc/ssl/private/mail.key
smtpd_use_tls = yes
smtpd_tls_security_level = may
smtp_tls_security_level = may
EOF

# Generate mail TLS certificate
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/mail.key \
  -out /etc/ssl/certs/mail.crt \
  -subj "/CN=mailgw.utcnbogyou.local"

rc-update add opendkim default
rc-service opendkim start
rc-service postfix restart

# SPF + DMARC DNS records (add to DNS server 10.20.0.20):
# address=/utcnbogyou.local/192.168.100.20
# txt-record=utcnbogyou.local,"v=spf1 ip4:192.168.100.20 -all"
# txt-record=mail._domainkey.utcnbogyou.local,"v=DKIM1; k=rsa; p=<PASTE_PUBLIC_KEY>"
# txt-record=_dmarc.utcnbogyou.local,"v=DMARC1; p=reject; rua=mailto:admin@utcnbogyou.local"

# === SSH Hardening ===
apk add openssh
cat > /etc/ssh/sshd_config << 'EOF'
Port 22
Protocol 2
PermitRootLogin prohibit-password
PubkeyAuthentication yes
PasswordAuthentication no
MaxAuthTries 3
MaxSessions 2
LoginGraceTime 30
ClientAliveInterval 300
X11Forwarding no
AllowTcpForwarding no
Banner /etc/ssh/banner
EOF
echo "AUTHORIZED ACCESS ONLY - HORUS DMZ Mail" > /etc/ssh/banner
ssh-keygen -A
rc-update add sshd default
rc-service sshd restart

# === Prometheus node_exporter ===
wget https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz
tar xzf node_exporter-1.7.0.linux-amd64.tar.gz
cp node_exporter-1.7.0.linux-amd64/node_exporter /usr/local/bin/
rc-update add node_exporter default
rc-service node_exporter start
```

### VPN Server — 192.168.100.30 (WireGuard) — ❌ DECOMMISSIONED (v21+, 2026-06-21)

> **DECOMMISSIONED:** The standalone DMZ WireGuard VPN server (.30) has been REMOVED. Remote-access
> and the Cairo site-to-site VPN are now terminated on the Palo Alto PA-VM itself (tunnel.1, pool
> 10.60.0.0/24 = VLAN 61 VPN-Pool). Its former switch port (DMZ-SW-1 e1/0) now hosts the Honeypot
> (192.168.100.50). The WireGuard configuration below is retained for historical reference only and
> is NOT deployed.

> **WireGuard** replaces OpenVPN/StrongSwan — faster (kernel-level), simpler (~4,000 lines of code
> vs 100,000+ for OpenVPN), modern crypto (ChaCha20 + Curve25519), built-in roaming support.
> Provides both **site-to-site** (branch office) and **remote access** (mobile users) VPN.

```bash
# Network
cat > /etc/network/interfaces << 'EOF'
auto lo
iface lo inet loopback
auto eth0
iface eth0 inet static
  address 192.168.100.30
  netmask 255.255.255.0
  gateway 192.168.100.1
EOF
echo "nameserver 10.20.0.20" > /etc/resolv.conf
rc-service networking restart

# Install WireGuard
apk update
apk add wireguard-tools iptables

# Enable IP forwarding
echo "net.ipv4.ip_forward = 1" >> /etc/sysctl.conf
sysctl -p

# Generate server keys
mkdir -p /etc/wireguard
wg genkey | tee /etc/wireguard/server_private.key | wg pubkey > /etc/wireguard/server_public.key
chmod 600 /etc/wireguard/server_private.key

# Generate client keys (remote user 1)
wg genkey | tee /etc/wireguard/client1_private.key | wg pubkey > /etc/wireguard/client1_public.key

# Generate client keys (remote user 2)
wg genkey | tee /etc/wireguard/client2_private.key | wg pubkey > /etc/wireguard/client2_public.key

# Generate site-to-site keys (branch office)
wg genkey | tee /etc/wireguard/branch_private.key | wg pubkey > /etc/wireguard/branch_public.key

# Read keys into variables
SERVER_PRIV=$(cat /etc/wireguard/server_private.key)
CLIENT1_PUB=$(cat /etc/wireguard/client1_public.key)
CLIENT2_PUB=$(cat /etc/wireguard/client2_public.key)
BRANCH_PUB=$(cat /etc/wireguard/branch_public.key)

# Server config
cat > /etc/wireguard/wg0.conf << EOF
[Interface]
Address = 10.60.0.1/24
ListenPort = 51820
PrivateKey = $SERVER_PRIV

# NAT and forwarding
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -A FORWARD -o wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -D FORWARD -o wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

# Remote User 1 (laptop/mobile)
[Peer]
PublicKey = $CLIENT1_PUB
AllowedIPs = 10.60.0.10/32

# Remote User 2 (laptop/mobile)
[Peer]
PublicKey = $CLIENT2_PUB
AllowedIPs = 10.60.0.11/32

# Site-to-Site: Branch Office (172.16.0.0/24)
[Peer]
PublicKey = $BRANCH_PUB
AllowedIPs = 10.60.0.20/32, 172.16.0.0/24
PersistentKeepalive = 25
EOF

chmod 600 /etc/wireguard/wg0.conf

# Start WireGuard
wg-quick up wg0

# Enable on boot
cat > /etc/init.d/wireguard << 'INITEOF'
#!/sbin/openrc-run
command="/usr/bin/wg-quick"
command_args="up wg0"
depend() { need net }
stop() { wg-quick down wg0 }
INITEOF
chmod +x /etc/init.d/wireguard
rc-update add wireguard default

# Print server public key (needed for client configs)
echo "=== Server Public Key (give to all clients) ==="
cat /etc/wireguard/server_public.key

# Print client configs
SERVER_PUB=$(cat /etc/wireguard/server_public.key)
CLIENT1_PRIV=$(cat /etc/wireguard/client1_private.key)
CLIENT2_PRIV=$(cat /etc/wireguard/client2_private.key)

echo "=== Client 1 Config (save as wg0.conf on client) ==="
cat << CLIENTEOF
[Interface]
Address = 10.60.0.10/24
PrivateKey = $CLIENT1_PRIV
DNS = 10.20.0.20

[Peer]
PublicKey = $SERVER_PUB
AllowedIPs = 10.0.0.0/8, 192.168.100.0/24
Endpoint = VPN_PUBLIC_IP:51820
PersistentKeepalive = 25
CLIENTEOF

echo "=== Client 2 Config ==="
cat << CLIENTEOF
[Interface]
Address = 10.60.0.11/24
PrivateKey = $CLIENT2_PRIV
DNS = 10.20.0.20

[Peer]
PublicKey = $SERVER_PUB
AllowedIPs = 10.0.0.0/8, 192.168.100.0/24
Endpoint = VPN_PUBLIC_IP:51820
PersistentKeepalive = 25
CLIENTEOF
```

> **WireGuard VPN Subnets:**
>
> | Subnet | Purpose |
> |--------|---------|
> | 10.60.0.0/24 | WireGuard tunnel addresses |
> | 10.60.0.1 | Server (this host) |
> | 10.60.0.10-19 | Remote access users |
> | 10.60.0.20 | Branch office site-to-site |
> | 172.16.0.0/24 | Branch office LAN (routed via tunnel) |
>
> **WireGuard vs Legacy VPN:**
>
> | | WireGuard | OpenVPN | IPSec (StrongSwan) |
> |---|-----------|---------|-------------------|
> | Code size | ~4,000 lines | ~100,000 lines | ~400,000 lines |
> | Speed | Fastest (kernel) | Slow (userspace) | Medium |
> | Crypto | ChaCha20 + Curve25519 | AES + RSA/certs | AES + DH groups |
> | Port | UDP 51820 | UDP 1194 | UDP 500 + 4500 |
> | Roaming | Built-in | Reconnect | Reconnect |
> | Config | 1 file, ~20 lines | Multiple files + PKI | Complex IKE config |

### WireGuard Verification

```bash
# Check interface is up
wg show wg0

# Check handshakes (once clients connect)
wg show wg0 latest-handshakes

# Test tunnel
ping 10.60.0.10

# Check routing
ip route | grep wg0
```

### DMZ Log Collector — 192.168.100.60

```bash
cat > /etc/network/interfaces << 'EOF'
auto lo
iface lo inet loopback
auto eth0
iface eth0 inet static
  address 192.168.100.60
  netmask 255.255.255.0
  gateway 192.168.100.1
EOF
echo "nameserver 10.20.0.20" > /etc/resolv.conf
rc-service networking restart
apk update && apk add rsyslog
cat > /etc/rsyslog.conf << 'EOF'
module(load="imudp")
input(type="imudp" port="514")
module(load="imtcp")
input(type="imtcp" port="514")
template(name="DMZLog" type="string"
  string="/var/log/dmz/%fromhost-ip%.log")
if ($fromhost-ip startswith "192.168.100.") then {
  action(type="omfile" dynaFile="DMZLog")
  stop
}
*.* /var/log/messages
EOF
mkdir -p /var/log/dmz
rc-update add rsyslog default
rc-service rsyslog start

# === Log Rotation ===
apk add logrotate
cat > /etc/logrotate.d/dmz << 'EOF'
/var/log/dmz/*.log {
    daily
    rotate 30
    compress
    delaycompress
    missingok
    notifempty
    create 640 root root
    postrotate
        /usr/bin/killall -HUP rsyslogd 2>/dev/null || true
    endscript
}
EOF

# === Prometheus node_exporter ===
wget https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz
tar xzf node_exporter-1.7.0.linux-amd64.tar.gz
cp node_exporter-1.7.0.linux-amd64/node_exporter /usr/local/bin/
rc-update add node_exporter default
rc-service node_exporter start
```

---

### Honeypot Server — 192.168.100.50

> **Purpose:** A fake SSH/HTTP server that attracts attackers. Any connection to this
> server is by definition suspicious — real users have no reason to access it.
> Honeypot alerts feed into NEXUS SOC for ML model correlation.
> Alpine VM on DMZ-SW-1 e1/0 (the former VPN-server port; VPN server decommissioned).

```bash
# Set hostname
echo "honeypot" > /etc/hostname
hostname honeypot

# Network
cat > /etc/network/interfaces << 'EOF'
auto lo
iface lo inet loopback
auto eth0
iface eth0 inet static
  address 192.168.100.50
  netmask 255.255.255.0
  gateway 192.168.100.1
EOF
echo "nameserver 10.20.0.20" > /etc/resolv.conf
rc-service networking restart

# Install SSH honeypot (Cowrie alternative: simple fake SSH)
apk update
apk add python3 py3-pip openssh

# Fake SSH on port 22 (real SSH moved to 2222)
sed -i 's/^Port 22/Port 2222/' /etc/ssh/sshd_config
rc-service sshd restart

# Simple Python honeypot — logs all connection attempts
mkdir -p /opt/honeypot
cat > /opt/honeypot/ssh_honeypot.py << 'PYEOF'
#!/usr/bin/env python3
"""Simple SSH Honeypot - logs all connection attempts to syslog"""
import socket
import threading
import datetime
import syslog
import time

HOST = "0.0.0.0"
PORTS = [22, 80, 443, 21, 3306, 8080, 8443]
BANNER = b"SSH-2.0-OpenSSH_8.9p1 Ubuntu-3ubuntu0.6\r\n"

def handle_client(conn, addr, port):
    try:
        timestamp = datetime.datetime.now().isoformat()
        msg = f"HONEYPOT ALERT: Connection from {addr[0]}:{addr[1]} to port {port} at {timestamp}"
        syslog.syslog(syslog.LOG_WARNING, msg)
        print(msg)
        if port == 22:
            conn.sendall(BANNER)
            data = conn.recv(1024)
            syslog.syslog(syslog.LOG_WARNING, f"HONEYPOT SSH data from {addr[0]}: {data[:100]}")
        elif port in [80, 443, 8080, 8443]:
            conn.sendall(b"HTTP/1.1 200 OK\r\nServer: Apache/2.4.41\r\n\r\n<html><body>Welcome</body></html>")
            data = conn.recv(4096)
            syslog.syslog(syslog.LOG_WARNING, f"HONEYPOT HTTP data from {addr[0]}: {data[:200]}")
        time.sleep(2)
    except Exception:
        pass
    finally:
        conn.close()

def listen_port(port):
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    s.bind((HOST, port))
    s.listen(5)
    print(f"Honeypot listening on port {port}")
    while True:
        conn, addr = s.accept()
        threading.Thread(target=handle_client, args=(conn, addr, port), daemon=True).start()

if __name__ == "__main__":
    syslog.openlog("honeypot", syslog.LOG_PID, syslog.LOG_LOCAL0)
    for port in PORTS:
        threading.Thread(target=listen_port, args=(port,), daemon=True).start()
    print(f"Honeypot active on ports {PORTS}")
    syslog.syslog(syslog.LOG_INFO, f"Honeypot started on ports {PORTS}")
    while True:
        time.sleep(3600)
PYEOF
chmod +x /opt/honeypot/ssh_honeypot.py

# Create init script
cat > /etc/init.d/honeypot << 'INITEOF'
#!/sbin/openrc-run
command="/usr/bin/python3"
command_args="/opt/honeypot/ssh_honeypot.py"
command_background=true
pidfile="/run/honeypot.pid"
depend() { need net }
INITEOF
chmod +x /etc/init.d/honeypot
rc-update add honeypot default
rc-service honeypot start

# Forward honeypot syslog to DMZ Log Collector
cat >> /etc/rsyslog.conf << 'EOF'
local0.* @192.168.100.60:514
EOF
```

> **Honeypot Ports:** 22 (SSH), 80 (HTTP), 443 (HTTPS), 21 (FTP), 3306 (MySQL), 8080, 8443
> Any connection = attacker reconnaissance. The ML model should flag source IPs
> that probe the honeypot as **PortScan** or **BruteForce** attack types.
>
> **DMZ-SW-1 update:** Honeypot uses e1/0 (former VPN-server port):
> ```
> conf t
> interface e1/0
>  description Honeypot_192.168.100.50
>  switchport mode private-vlan host
>  switchport private-vlan host-association 100 101
>  spanning-tree portfast edge
>  spanning-tree bpduguard enable
>  no shutdown
> end
> ```
>
> **PA-VM rule for honeypot** (allow ALL traffic to honeypot — that is the point):
> ```
> set rulebase security rules Allow-Internet-to-Honeypot from UNTRUST to DMZ source any destination 192.168.100.50 application any action allow
> set rulebase security rules Allow-Internet-to-Honeypot log-setting FORWARD-TO-IDS
> commit
> ```
```

---


---

*HORUS (UTCNBOGYOU) — Section G3: DMZ Switch + Servers*
*Phases 36-37 — v21 Final — May 2026*
