# Khufu Enterprise Network — EVE-NG Lab & Configurations

The resilient, micro-segmented **three-tier enterprise network** that the
**HORUS** hierarchical intrusion-detection system runs inside. This repository
holds the EVE-NG lab export and the device configurations for the network
described in the bachelor thesis *"Design and Implementation of a Resilient
Three-Tier Enterprise Network with Protocol-Level Micro-Segmentation and the
HORUS Hierarchical XGBoost Intrusion-Detection System."*

The HORUS application itself lives in a separate repository:
**https://github.com/AbanoubYossef/Horus-IDS**

## What's here

| Path | Contents |
|---|---|
| `eve-ng-export/` | Full EVE-NG lab: `lecinta.unl` topology + per-node directories (`node_*`) with NVRAM, VLAN databases and VM disk images. Importable directly into EVE-NG. |
| `eve-ng-export/configs/` | The text **startup configurations** of every device (`node_*_startup.cfg`) — the rebuildable IP of the lab. |
| `network-config-docs/` | Version-21 audit and design documentation: per-section build notes (Layer-2, Layer-3, services, L2/L3 security, monitoring/IDS, edge/DMZ/branch), port/IP maps, loopback plan and the final config audit. |

> Large binary node state (`*.qcow2`, `nvram_*`, `vlan.dat*`) is stored with
> **Git LFS**. Install Git LFS (`git lfs install`) before cloning to fetch them.

## Topology at a glance

- ~80 devices: 2 core, 4 distribution, 2 server-aggregation, 12 access, edge
  (dual-ISP eBGP/iBGP), Palo Alto perimeter firewall, IOS internal zone-based
  firewall, DMZ, and a Cairo branch over an IPsec/IKEv2 VPN.
- High availability: LACP, Rapid-PVST+, multi-area (totally-stubby) OSPF, HSRP
  with IP-SLA tracking, dual-homed server farm.
- Security: protocol-level micro-segmentation (VACLs + time-based ACLs), Layer-2
  hardening (port security, DHCP snooping, DAI, BPDU guard), control-plane
  policing, multi-vendor firewall boundary.
- Telemetry to HORUS: server-uplink **RSPAN** mirror + **Flexible NetFlow**
  export (syslog and SNMP for monitoring only).

## Rebuilding the lab

1. Install Git LFS, then clone:
   ```bash
   git lfs install
   git clone https://github.com/AbanoubYossef/Khufu-Enterprise-Network.git
   ```
2. Import `eve-ng-export/lecinta.unl` into EVE-NG (place the lab under
   `/opt/unetlab/labs/` and fix permissions with `/opt/unetlab/wrappers/unl_wrapper -a fixpermissions`).
3. Provide your own licensed vendor node images (Cisco IOL/IOSv, Palo Alto PA-VM)
   where required — these are **not** redistributed here.
4. The per-device text configs in `eve-ng-export/configs/` can be pasted onto a
   freshly booted node if you prefer to rebuild from scratch.

## ⚠️ Lab credentials

These are **lab** configurations. They contain a single shared convenience
credential (`Ci$c0@UTCN123`) and lab routing/SNMP keys. In a production
deployment these would be replaced by a TACACS+/RADIUS scheme. Do not reuse
these credentials anywhere real.
