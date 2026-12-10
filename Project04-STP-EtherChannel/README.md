# Project 04 — Rapid PVST+ (STP) & EtherChannel (LACP / PAgP)

![Cisco Packet Tracer](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-049FD9?style=for-the-badge&logo=cisco&logoColor=white)
![Level](https://img.shields.io/badge/Level-Intermediate-F59E0B?style=for-the-badge)
![Topics](https://img.shields.io/badge/Topics-Rapid%20PVST%2B%20%7C%20LACP%20%7C%20PAgP-orange?style=for-the-badge)

## Overview

This lab implements a **redundant Layer 2 enterprise campus topology** (Distribution + Access layers) using **Rapid PVST+ (IEEE 802.1w)** and **EtherChannel** link aggregation across four Cisco Catalyst 2960-24TT switches (`DSW1`, `DSW2`, `S1`, `S2`).

To eliminate single points of failure while maximizing uplink utilization, **Per-VLAN Root Bridge load balancing** is configured between `DSW1` and `DSW2`, alongside **LACP (`Po1`)** at the distribution layer and **PAgP (`Po2`)** at the access layer. Access ports are hardened with **PortFast** and **BPDU Guard**, unused ports are shut down in a blackhole VLAN (`VLAN 999`), and all trunks enforce **Native VLAN 999**, DTP suppression (`switchport nonegotiate`), and explicit VLAN pruning (`allowed vlan`).

---

## Topology

![Network Topology](screenshots/topology.png)

**Design Highlights:**
- **Distribution Layer (`DSW1`, `DSW2`):** Dual distribution switches interconnected via a 2 Gbps **LACP EtherChannel (`Po1`)** on `Gig0/1–2`, each providing redundant 802.1Q trunk uplinks to both access switches.
- **Access Layer (`S1`, `S2`):** Two floor switches interconnected via a **PAgP EtherChannel (`Po2`)** on `Fa0/21–22` and dual-homed to both `DSW1` (`Fa0/23`) and `DSW2` (`Fa0/24`).
- **Per-VLAN Load Balancing:** `DSW1` acts as the Root Bridge for `VLAN 10, 20`, while `DSW2` acts as the Root Bridge for `VLAN 30, 99`, utilizing both uplinks simultaneously without Layer 2 loops.

---

## VLAN & Root Bridge Plan

| VLAN ID | Name | Purpose | Network | Primary Root | Secondary Root |
|---|---|---|---|---|---|
| 10 | `Sales` | Sales Department | `192.168.10.0/24` | `DSW1` | `DSW2` |
| 20 | `HR` | Human Resources | `192.168.20.0/24` | `DSW1` | `DSW2` |
| 30 | `IT` | IT Department | `192.168.30.0/24` | `DSW2` | `DSW1` |
| 99 | `Management` | Switch Management SVIs | `192.168.99.0/24` | `DSW2` | `DSW1` |
| 999 | `Native_Unused` | Native VLAN & Blackhole for Unused Ports | — | — | — |

---

## EtherChannel Plan

| Port-Channel | Local Switch & Ports | Remote Switch & Ports | Protocol & Mode | Role |
|---|---|---|---|---|
| `Po1` | `DSW1` (`Gig0/1–2`) | `DSW2` (`Gig0/1–2`) | **LACP** (`active` / `active`) | Distribution Interlink Trunk |
| `Po2` | `S1` (`Fa0/21–22`) | `S2` (`Fa0/21–22`) | **PAgP** (`desirable` / `desirable`) | Access Interlink Trunk |

---

## Addressing Table

| Device | Interface | IP Address | Subnet Mask | VLAN / Role |
|---|---|---|---|---|
| `DSW1` | `VLAN 99` (SVI) | `192.168.99.10` | `255.255.255.0` | Distribution Switch 1 |
| `DSW2` | `VLAN 99` (SVI) | `192.168.99.20` | `255.255.255.0` | Distribution Switch 2 |
| `S1` | `VLAN 99` (SVI) | `192.168.99.11` | `255.255.255.0` | Access Switch 1 |
| `S2` | `VLAN 99` (SVI) | `192.168.99.12` | `255.255.255.0` | Access Switch 2 |
| `PC1` | `FastEthernet0` | `192.168.10.11` | `255.255.255.0` | VLAN 10 (Sales) — `S1 Fa0/1` |
| `PC2` | `FastEthernet0` | `192.168.20.12` | `255.255.255.0` | VLAN 20 (HR) — `S1 Fa0/2` |
| `PC3` | `FastEthernet0` | `192.168.30.13` | `255.255.255.0` | VLAN 30 (IT) — `S1 Fa0/3` |
| `PC4` | `FastEthernet0` | `192.168.10.14` | `255.255.255.0` | VLAN 10 (Sales) — `S2 Fa0/1` |
| `PC5` | `FastEthernet0` | `192.168.20.15` | `255.255.255.0` | VLAN 20 (HR) — `S2 Fa0/2` |
| `PC6` | `FastEthernet0` | `192.168.30.16` | `255.255.255.0` | VLAN 30 (IT) — `S2 Fa0/3` |

---

## Configuration Tasks

1. **Basic Device Hardening:** Configured hostnames, `no ip domain-lookup`, encrypted `enable secret`, `service password-encryption`, and MOTD banners on `DSW1`, `DSW2`, `S1`, and `S2`.
2. **VLAN Creation & Port Security:** Created VLANs `10 (Sales)`, `20 (HR)`, `30 (IT)`, `99 (Management)`, and `999 (Native_Unused)` across all switches; shut down all unused ports and assigned them to `VLAN 999`.
3. **EtherChannel Aggregation:**
   - Bundled `Gig0/1–2` between `DSW1` and `DSW2` into **`Po1`** using **LACP** (`channel-group 1 mode active`).
   - Bundled `Fa0/21–22` between `S1` and `S2` into **`Po2`** using **PAgP** (`channel-group 2 mode desirable`).
4. **802.1Q Trunking & Hardening:** Configured all Port-Channels and cross-layer uplinks with `switchport mode trunk`, `switchport trunk native vlan 999`, `switchport trunk allowed vlan 10,20,30,99`, and `switchport nonegotiate`.
5. **Rapid PVST+ & Root Bridge Election:** Enabled `spanning-tree mode rapid-pvst` globally and configured `DSW1` as primary root for VLANs `10, 20` (priority `24576`) and `DSW2` as primary root for VLANs `30, 99` (priority `24576`), with mutual secondary priorities (`28672`).
6. **Edge Optimization & Protection:** Enabled `spanning-tree portfast` and `spanning-tree bpduguard enable` on all PC-facing access ports (`Fa0/1–3` on `S1` and `S2`).

---

## Verification

| Test | Source | Target | Purpose | Result |
|---|---|---|---|---|
| LACP EtherChannel | `DSW1` / `DSW2` | `show etherchannel summary` | Verify `Po1(SU)` with `Gig0/1(P)` and `Gig0/2(P)` | Pass |
| PAgP EtherChannel | `S1` / `S2` | `show etherchannel summary` | Verify `Po2(SU)` with `Fa0/21(P)` and `Fa0/22(P)` | Pass |
| Rapid PVST+ Root Election | `DSW1` | `show spanning-tree vlan 20` / `30` | Verify `DSW1` is Root for VLAN 20 and `DSW2` via `Po1` for VLAN 30 | Pass |
| Per-VLAN Trunk Forwarding | `S2` | `show interfaces trunk` | Verify `Fa0/23` forwards `10,20` and `Fa0/24` forwards `30,99` | Pass |
| Intra-VLAN Connectivity | `PC1`, `PC2`, `PC3` | `PC4`, `PC5`, `PC6` | Verify end-to-end Layer 2 reachability within each VLAN | Pass |
| Management SVI Reachability | `DSW1` | `DSW2`, `S1`, `S2` (`192.168.99.x`) | Verify management plane connectivity across all switches | Pass |
| Link & Uplink Failover | `DSW1` / `S1` | `Po1` & `Fa0/23` shutdown test | Verify zero-drop EtherChannel failover and rapid STP reconvergence | Pass |

### Verification Screenshots

**1. Distribution Layer LACP EtherChannel (`DSW1#show etherchannel summary`)**
![DSW1 LACP EtherChannel](screenshots/verify-etherchannel.png)

**2. Access Layer PAgP EtherChannel (`S1#show etherchannel summary`)**
![S1 PAgP EtherChannel](screenshots/verify-etherchannel(2).png)

**3. Per-VLAN Rapid PVST+ Root Bridge Verification (`DSW1#show spanning-tree`)**
![DSW1 Rapid PVST+ Verification](screenshots/verify-stp.png)

**4. End-to-End Intra-VLAN Ping Test (`PC1` → `PC4`)**
![Ping Verification](screenshots/verify-ping.png)

---

## Project Files

| File | Description |
|---|---|
| [Project04-STP-EtherChannel.pkt](Project04-STP-EtherChannel.pkt) | Cisco Packet Tracer lab file |
| [screenshots/topology.png](screenshots/topology.png) | Logical network topology diagram |
| [configs/DSW1-running-config.txt](configs/DSW1-running-config.txt) | Full running configuration of `DSW1` |
| [configs/DSW2-running-config.txt](configs/DSW2-running-config.txt) | Full running configuration of `DSW2` |
| [configs/S1-running-config.txt](configs/S1-running-config.txt) | Full running configuration of `S1` |
| [configs/S2-running-config.txt](configs/S2-running-config.txt) | Full running configuration of `S2` |

---

## Skills Demonstrated

- Redundant enterprise campus switching design (Distribution + Access layers)
- Rapid PVST+ (802.1w) configuration and Per-VLAN Root Bridge load balancing
- Link aggregation using both LACP (IEEE 802.3ad) and Cisco PAgP
- Edge port hardening and convergence optimization (PortFast & BPDU Guard)
- 802.1Q trunk security (Native VLAN 999, VLAN pruning, DTP suppression, unused port shutdown)
- Link/uplink failover testing and CLI verification

> **Note:** All passwords and credentials in these configuration files are for lab/educational purposes only and are not used in production environments.
