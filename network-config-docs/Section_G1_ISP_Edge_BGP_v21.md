# HORUS Project — UTCNBOGYOU Enterprise Network
> *An AI-Powered Enterprise Network Architecture with Protocol-Level Micro-Segmentation and XGBoost-Based Intrusion Detection*

---

# Section G1 — ISP + Edge Routers + Branch Office

> **Phases 33, 34, 41 — Outside Zone + BGP + Branch VPN**
> ISP simulation, dual-ISP eBGP/iBGP, route filtering, anti-spoofing, IP SLA failover, branch office WireGuard

---

# Phase 33 — ISP Routers

> **This phase ONLY:** Simulated ISP routers providing default route via eBGP.

### ISP-1 Router (AS 100)

```
conf t
hostname ISP-1

! Downlink to Edge-R1 (eBGP peering)
interface e0/0
 ip address 203.0.113.1 255.255.255.252
 ip nat inside
 no shutdown

! Cloud9 — real internet access
interface e0/1
 description Cloud9-Internet
 ip address 10.255.99.100 255.255.255.0
 ip nat outside
 no shutdown

interface Loopback0
 ip address 8.8.8.1 255.255.255.255

! Real internet via Cloud9 (replaces Null0 black hole)
ip route 0.0.0.0 0.0.0.0 10.255.99.1

! NAT for all internal traffic going to real internet
ip access-list extended NAT-OUT
 permit ip 10.0.0.0 0.255.255.255 any
 permit ip 192.168.100.0 0.0.0.255 any
 permit ip 172.16.0.0 0.0.255.255 any
 permit ip 203.0.113.0 0.0.0.3 any
 permit ip 198.51.100.0 0.0.0.3 any
ip nat inside source list NAT-OUT interface e0/1 overload

router bgp 100
 bgp log-neighbor-changes
 neighbor 203.0.113.2 remote-as 65001
 neighbor 203.0.113.2 password Ci$c0@UTCN123
 address-family ipv4
  network 0.0.0.0 mask 0.0.0.0
  neighbor 203.0.113.2 activate
end
```

### ISP-2 Router (AS 200)

```
conf t
hostname ISP-2

! Downlink to Edge-R2 (eBGP peering)
interface e0/0
 ip address 198.51.100.1 255.255.255.252
 ip nat inside
 no shutdown

! Cloud9 — real internet access
interface e0/1
 description Cloud9-Internet
 ip address 10.255.99.200 255.255.255.0
 ip nat outside
 no shutdown

interface Loopback0
 ip address 8.8.8.2 255.255.255.255

! Real internet via Cloud9 (replaces Null0 black hole)
ip route 0.0.0.0 0.0.0.0 10.255.99.1

! NAT for all internal traffic going to real internet
ip access-list extended NAT-OUT
 permit ip 10.0.0.0 0.255.255.255 any
 permit ip 192.168.100.0 0.0.0.255 any
 permit ip 172.16.0.0 0.0.255.255 any
 permit ip 203.0.113.0 0.0.0.3 any
 permit ip 198.51.100.0 0.0.0.3 any
ip nat inside source list NAT-OUT interface e0/1 overload

router bgp 200
 bgp log-neighbor-changes
 neighbor 198.51.100.2 remote-as 65001
 neighbor 198.51.100.2 password Ci$c0@UTCN123
 address-family ipv4
  network 0.0.0.0 mask 0.0.0.0
  neighbor 198.51.100.2 activate
end
```

### ISP Verification
```
! Test Cloud9 internet access
ping 10.255.99.1
ping 8.8.8.8
```


```
show ip bgp summary
show ip bgp
show ip route bgp
```

---

# Phase 34 — Edge Routers (eBGP + iBGP)

> **This phase ONLY:** Edge router interfaces, eBGP to ISPs, iBGP between edges, route-maps.

### Edge-R1 (AS 65001)

```
conf t
hostname Edge-R1
interface Loopback0
 ip address 10.255.0.11 255.255.255.255
interface e0/0
 ip address 203.0.113.2 255.255.255.252
 no shutdown
interface e0/1
 ip address 10.0.100.1 255.255.255.252
 no shutdown
interface e0/2
 ip address 10.0.101.1 255.255.255.252
 no shutdown
ip prefix-list DEFAULT-ONLY seq 5 permit 0.0.0.0/0
ip prefix-list INTERNAL seq 5 permit 10.0.0.0/8 le 32
ip prefix-list INTERNAL seq 10 permit 192.168.100.0/24
route-map ISP1-IN permit 10
 match ip address prefix-list DEFAULT-ONLY
route-map ISP1-IN deny 20
route-map ISP1-OUT permit 10
 match ip address prefix-list INTERNAL
route-map ISP1-OUT deny 20
router bgp 65001
 bgp router-id 10.255.0.11
 bgp log-neighbor-changes
 neighbor 203.0.113.1 remote-as 100
 neighbor 10.0.100.2 remote-as 65001
 neighbor 10.0.100.2 next-hop-self
 address-family ipv4
  redistribute connected
  neighbor 203.0.113.1 activate
  neighbor 203.0.113.1 route-map ISP1-IN in
  neighbor 203.0.113.1 route-map ISP1-OUT out
  neighbor 10.0.100.2 activate
ip route 192.168.100.0 255.255.255.0 10.0.101.2

! Base hardening
service password-encryption
username UTCNBOGYOU privilege 15 secret Ci$c0@UTCN123
ip domain-name utcnbogyou.local
ip ssh version 2
crypto key generate rsa modulus 2048
line con 0
 exec-timeout 0 0
 logging synchronous
line vty 0 4
 exec-timeout 5 0
 login local
 transport input ssh
banner motd ^C
  AUTHORIZED ACCESS ONLY - HORUS Edge-R1
^C
end
```

### Edge-R2 (AS 65001)

```
conf t
hostname Edge-R2
interface Loopback0
 ip address 10.255.0.12 255.255.255.255
interface e0/0
 ip address 198.51.100.2 255.255.255.252
 no shutdown
interface e0/1
 ip address 10.0.100.2 255.255.255.252
 no shutdown
interface e0/2
 ip address 10.0.102.1 255.255.255.252
 no shutdown
ip prefix-list DEFAULT-ONLY seq 5 permit 0.0.0.0/0
ip prefix-list INTERNAL seq 5 permit 10.0.0.0/8 le 32
ip prefix-list INTERNAL seq 10 permit 192.168.100.0/24
route-map ISP2-IN permit 10
 match ip address prefix-list DEFAULT-ONLY
route-map ISP2-IN deny 20
route-map ISP2-OUT permit 10
 match ip address prefix-list INTERNAL
route-map ISP2-OUT deny 20
router bgp 65001
 bgp router-id 10.255.0.12
 bgp log-neighbor-changes
 neighbor 198.51.100.1 remote-as 200
 neighbor 10.0.100.1 remote-as 65001
 neighbor 10.0.100.1 next-hop-self
 address-family ipv4
  redistribute connected
  neighbor 198.51.100.1 activate
  neighbor 198.51.100.1 route-map ISP2-IN in
  neighbor 198.51.100.1 route-map ISP2-OUT out
  neighbor 10.0.100.1 activate
ip route 192.168.100.0 255.255.255.0 10.0.102.2

service password-encryption
username UTCNBOGYOU privilege 15 secret Ci$c0@UTCN123
ip domain-name utcnbogyou.local
ip ssh version 2
crypto key generate rsa modulus 2048
line con 0
 exec-timeout 0 0
 logging synchronous
line vty 0 4
 exec-timeout 5 0
 login local
 transport input ssh
banner motd ^C
  AUTHORIZED ACCESS ONLY - HORUS Edge-R2
^C
end
```


### Edge-R1 — Security Hardening + BGP Tuning

```
conf t
! === Anti-Spoofing: Block bogons and RFC1918 on outside ===
ip access-list extended ANTI-SPOOF-IN
 deny ip 10.0.0.0 0.255.255.255 any
 deny ip 172.16.0.0 0.15.255.255 any
 deny ip 192.168.0.0 0.0.255.255 any
 deny ip 127.0.0.0 0.255.255.255 any
 deny ip 0.0.0.0 0.255.255.255 any
 deny ip 224.0.0.0 31.255.255.255 any
 permit ip any any

interface e0/0
 ip access-group ANTI-SPOOF-IN in
 ip verify unicast source reachable-via rx

! === BGP Tuning ===
! AS-path prepending on Edge-R2 to make ISP1 preferred inbound
! (Apply on Edge-R2 only)

! Local preference to prefer ISP1 for outbound
route-map ISP1-IN permit 10
 match ip address prefix-list DEFAULT-ONLY
 set local-preference 200

router bgp 65001

! Rate limit ICMP on outside interface
rate-limit input access-group rate-limit 100 8000 conform-action transmit exceed-action drop
end
```

### Edge-R2 — Security Hardening + AS-Path Prepending

```
conf t
ip access-list extended ANTI-SPOOF-IN
 deny ip 10.0.0.0 0.255.255.255 any
 deny ip 172.16.0.0 0.15.255.255 any
 deny ip 192.168.0.0 0.0.255.255 any
 deny ip 127.0.0.0 0.255.255.255 any
 deny ip 0.0.0.0 0.255.255.255 any
 deny ip 224.0.0.0 31.255.255.255 any
 permit ip any any

interface e0/0
 ip access-group ANTI-SPOOF-IN in
 ip verify unicast source reachable-via rx

! AS-path prepending to make ISP2 backup (less preferred inbound)
route-map ISP2-OUT permit 10
 match ip address prefix-list INTERNAL
 set as-path prepend 65001 65001

! Lower local-preference for ISP2 (less preferred outbound)
route-map ISP2-IN permit 10
 match ip address prefix-list DEFAULT-ONLY
 set local-preference 100

router bgp 65001
end
```

### Edge-R1 — BGP Hardening (Critical)

```
conf t
router bgp 65001
 ! MD5 authentication on all BGP sessions
 neighbor 203.0.113.1 password Ci$c0@UTCN123
 neighbor 10.0.100.2 password Ci$c0@UTCN123

 ! TTL Security (GTSM) — prevents remote BGP spoofing
 neighbor 203.0.113.1 ttl-security hops 1
 neighbor 10.0.100.2 ttl-security hops 1

 ! Max-prefix limit — prevents route table overflow
 neighbor 203.0.113.1 maximum-prefix 10 80 warning-only
 neighbor 10.0.100.2 maximum-prefix 100 80 warning-only

 ! Soft-reconfiguration — policy changes without BGP reset
 address-family ipv4
  neighbor 203.0.113.1 soft-reconfiguration inbound
  neighbor 10.0.100.2 soft-reconfiguration inbound

! IP SLA for ISP-1 monitoring (auto-failover)
ip sla 1
 icmp-echo 203.0.113.1 source-interface e0/0
 frequency 5
ip sla schedule 1 life forever start-time now
track 1 ip sla 1 reachability

! Conditional default route via ISP-1 (only if ISP-1 is reachable)
ip route 0.0.0.0 0.0.0.0 203.0.113.1 track 1
ip route 0.0.0.0 0.0.0.0 10.0.100.2 200
end
```

### Edge-R2 — BGP Hardening (Critical)

```
conf t
router bgp 65001
 neighbor 198.51.100.1 password Ci$c0@UTCN123
 neighbor 10.0.100.1 password Ci$c0@UTCN123
 neighbor 198.51.100.1 ttl-security hops 1
 neighbor 10.0.100.1 ttl-security hops 1
 neighbor 198.51.100.1 maximum-prefix 10 80 warning-only
 neighbor 10.0.100.1 maximum-prefix 100 80 warning-only
 address-family ipv4
  neighbor 198.51.100.1 soft-reconfiguration inbound
  neighbor 10.0.100.1 soft-reconfiguration inbound

ip sla 2
 icmp-echo 198.51.100.1 source-interface e0/0
 frequency 5
ip sla schedule 2 life forever start-time now
track 2 ip sla 2 reachability
ip route 0.0.0.0 0.0.0.0 198.51.100.1 track 2
end
```

> **BGP MD5 + ISP-1 must also add password:**
> On ISP-1: `router bgp 100` → `neighbor 203.0.113.2 password Ci$c0@UTCN123`
> On ISP-2: `router bgp 200` → `neighbor 198.51.100.2 password Ci$c0@UTCN123`

### Edge-R1, Edge-R2 — CoPP (Same as Campus)

```
conf t
ip access-list extended COPP-BGP
 permit tcp any any eq bgp
 permit tcp any eq bgp any

class-map match-all CM-BGP
 match access-group name COPP-BGP

policy-map COPP-EDGE
 class CM-BGP
  police rate 128000 bps burst 16000 bytes
   conform-action transmit
   exceed-action drop
 class class-default
  police rate 256000 bps burst 32000 bytes
   conform-action transmit
   exceed-action drop

control-plane
 service-policy input COPP-EDGE
end
```

### Edge-R1, Edge-R2 — FNF (29-field NetFlow to IDS)

```
conf t
flow record NEXUS-RECORD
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

flow exporter NEXUS-EXPORT
 destination 10.40.0.10
 source Loopback0
 transport udp 2055
 template data timeout 60

flow monitor NEXUS-MON
 record NEXUS-RECORD
 exporter NEXUS-EXPORT
 cache timeout active 60
 cache timeout inactive 15

interface e0/0
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface e0/1
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
interface e0/2
 ip flow monitor NEXUS-MON input
 ip flow monitor NEXUS-MON output
end
```
### Edge Verification

```
show ip bgp summary
show ip bgp
show ip route
ping 203.0.113.1
ping 198.51.100.1
```

---


---

# Phase 41 — Branch Office Egypt (Site-to-Site VPN)

> **This phase ONLY:** Remote branch office with WireGuard site-to-site VPN tunnel
> back to campus through the DMZ VPN Server.
>
> **4 devices:** RouterBranchEgypt (IOL L3), Branch-SW (IOL L2), Branch-WG (Alpine WireGuard), Win (Windows PC)

---

## Branch Architecture

```
Cloud9 (Internet - 10.255.99.0/24)
    |
Cloud9 (Internet - 10.255.99.0/24)
    |
    +-- e0/1 --> Win (Windows PC - 172.16.0.10/24)
    |
    +-- e0/2 --> Branch-WG (Alpine WireGuard - 172.16.0.20/24)
                    |
                    +-- WireGuard tunnel --> 192.168.100.30 (VPN Server)
                        Tunnel: 10.60.0.20 <-> 10.60.0.1
                        Routes: 10.0.0.0/8 + 192.168.100.0/24
```

## Branch Device Reference

| Device | IP | Role |
|--------|-----|------|
| RouterBranchEgypt | WAN: 10.255.99.150 / LAN: 172.16.0.1 | Branch router + NAT |
| Branch-SW | - (L2 only) | Branch LAN switch |
| Branch-WG | 172.16.0.20 / tunnel: 10.60.0.20 | WireGuard VPN endpoint |
| Win | 172.16.0.10 (DHCP) | Branch user PC |

---

### RouterBranchEgypt (IOL L3)

> **Topology:** RouterBranchEgypt e0/1 → Branch-SW (L2) → Branch-WG + Win
> Branch-SW is a simple L2 switch (no config needed) connecting both
> Branch-WG and Win to the same LAN segment on e0/1.

```
conf t
hostname RouterBranchEgypt

! WAN interface (to Cloud9 — real internet)
interface e0/0
 ip address 10.255.99.150 255.255.255.0
 ip nat outside
 no shutdown

! LAN interface (to Branch-SW → Branch-WG + Win)
interface e0/1
 ip address 172.16.0.1 255.255.255.0
 ip nat inside
 no shutdown

! Unused ports — blackholed
interface e0/2
 no ip address
 shutdown
 description UNUSED-BLACKHOLED

interface e0/3
 no ip address
 shutdown
 description UNUSED-BLACKHOLED

! NAT overload for internet access
ip access-list extended NAT-BRANCH
 permit ip 172.16.0.0 0.0.0.255 any
ip nat inside source list NAT-BRANCH interface e0/0 overload

! Default route via Cloud9 (internet)
ip route 0.0.0.0 0.0.0.0 10.255.99.1

! Route campus traffic via Branch-WG (WireGuard tunnel)
ip route 10.0.0.0 255.0.0.0 172.16.0.20
ip route 192.168.100.0 255.255.255.0 172.16.0.20
ip route 10.60.0.0 255.255.255.0 172.16.0.20

! DHCP for branch LAN (Win gets IP automatically)
ip dhcp pool BRANCH-LAN
 network 172.16.0.0 255.255.255.0
 default-router 172.16.0.1
 dns-server 8.8.8.8 8.8.4.4
 domain-name branch.utcnbogyou.local
 lease 1
ip dhcp excluded-address 172.16.0.1 172.16.0.19

! Base hardening
no ip domain-lookup
service password-encryption
username UTCNBOGYOU privilege 15 secret Ci$c0@UTCN123
ip ssh version 2
ip domain-name branch.utcnbogyou.local
crypto key generate rsa modulus 2048
login block-for 120 attempts 3 within 60
line con 0
 exec-timeout 0 0
 logging synchronous
line vty 0 4
 exec-timeout 5 0
 login local
 transport input ssh
banner motd ^C
  AUTHORIZED ACCESS ONLY - HORUS Branch Egypt
^C
end
```

---

### Branch-WG (Alpine VM — WireGuard Client)

```bash
# Set hostname
echo "branch-wg" > /etc/hostname
hostname branch-wg

# Network
cat > /etc/network/interfaces << 'EOF'
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
  address 172.16.0.20
  netmask 255.255.255.0
  gateway 172.16.0.1
EOF
echo "nameserver 8.8.8.8" > /etc/resolv.conf
rc-service networking restart

# Enable IP forwarding
echo "net.ipv4.ip_forward = 1" >> /etc/sysctl.conf
sysctl -p

# Install WireGuard
apk update
apk add wireguard-tools

# Generate client keys
mkdir -p /etc/wireguard
wg genkey | tee /etc/wireguard/private.key | wg pubkey > /etc/wireguard/public.key
chmod 600 /etc/wireguard/private.key

PRIV=$(cat /etc/wireguard/private.key)
PUB=$(cat /etc/wireguard/public.key)
echo "=== Branch-WG Public Key (add to VPN Server) ==="
echo "$PUB"

# WireGuard client config
# Replace SERVER_PUBLIC_KEY with actual key from VPN Server
# Replace VPN_SERVER_PUBLIC_IP with the PA-VM outside IP or Edge-R1 IP
cat > /etc/wireguard/wg0.conf << EOF
[Interface]
Address = 10.60.0.20/24
PrivateKey = $PRIV

PostUp = iptables -A FORWARD -i wg0 -o eth0 -j ACCEPT; iptables -A FORWARD -i eth0 -o wg0 -j ACCEPT
PostDown = iptables -D FORWARD -i wg0 -o eth0 -j ACCEPT; iptables -D FORWARD -i eth0 -o wg0 -j ACCEPT

[Peer]
PublicKey = SERVER_PUBLIC_KEY_HERE
Endpoint = VPN_SERVER_PUBLIC_IP:51820
AllowedIPs = 10.0.0.0/8, 192.168.100.0/24, 10.60.0.0/24
PersistentKeepalive = 25
EOF

chmod 600 /etc/wireguard/wg0.conf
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
```

---

### Update VPN Server — Add Branch Peer

> After Branch-WG generates its keys, add the peer on the VPN Server (192.168.100.30):

```bash
# On VPN Server:
wg-quick down wg0

# Add branch peer (replace BRANCH_WG_PUBLIC_KEY with actual key)
cat >> /etc/wireguard/wg0.conf << 'EOF'

# Site-to-Site: Branch Egypt (172.16.0.0/24)
[Peer]
PublicKey = BRANCH_WG_PUBLIC_KEY_HERE
AllowedIPs = 10.60.0.20/32, 172.16.0.0/24
PersistentKeepalive = 25
EOF

wg-quick up wg0
```

---

### Windows PC (Win)

> Set in Windows Network Settings (or use DHCP from RouterBranchEgypt):
>
> | Setting | Value |
> |---------|-------|
> | IP | 172.16.0.10 (or DHCP) |
> | Subnet | 255.255.255.0 |
> | Gateway | 172.16.0.1 |
> | DNS | 10.20.0.20 |

---

### Branch VPN Testing

```bash
# Step 1: On Branch-WG, verify tunnel
wg show wg0
ping 10.60.0.1              # VPN Server tunnel IP

# Step 2: Test campus access through tunnel
ping 192.168.100.30          # VPN Server real IP
ping 10.20.0.10              # App-Server
ping 10.40.0.10              # IDS

# Step 3: From Windows PC
ping 10.20.0.10              # App-Server through tunnel
ping 10.21.0.10              # File-Server through tunnel

# Step 4: From campus, test reverse path
ping 172.16.0.20             # Branch-WG through tunnel
ping 172.16.0.10             # Windows PC through tunnel
```


---

*HORUS (UTCNBOGYOU) — Section G1: ISP + Edge + Branch*
*Phases 33, 34, 41 — v21 Final — May 2026*
