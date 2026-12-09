# Project 03 — VLANs, 802.1Q Trunking & Inter-VLAN Routing (Router-on-a-Stick)

![Cisco Packet Tracer](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-049FD9?style=for-the-badge&logo=cisco&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner%2B-2EA44F?style=for-the-badge)
![Topics](https://img.shields.io/badge/Topics-VLANs%20%7C%20Trunking%20%7C%20ROAS-orange?style=for-the-badge)

## Overview

This lab implements a **hierarchical enterprise network** (Distribution + Access layers) with logical segmentation using **VLANs**, **802.1Q trunk links**, and **Inter-VLAN Routing** via **Router-on-a-Stick (ROAS)** on a Cisco ISR 4331 router.

A dedicated **Management VLAN (VLAN 99)** with Switch Virtual Interfaces (SVIs) is configured on all switches for remote management, while the **Native VLAN** is changed from default VLAN 1 to an unused **VLAN 999** alongside DTP suppression (`switchport nonegotiate`) and explicit trunk VLAN pruning (`allowed vlan`) as security best practices.

---

## Topology

![Network Topology](screenshots/topology.png)

**Design Highlights:**
- **Distribution Layer (`DSW1`):** Aggregates uplink trunks from both access switches (`S1`, `S2`) and connects to `R1` over a 1 Gbps GigabitEthernet trunk.
- **Access Layer (`S1`, `S2`):** Two floor switches providing access ports for three departments (`Sales`, `HR`, `IT`).
- **Routing Layer (`R1`):** Performs Inter-VLAN routing using 802.1Q subinterfaces on `GigabitEthernet0/0/0`.

---

## VLAN Plan

| VLAN ID | Name | Purpose | Network | Default Gateway (`R1`) |
|---|---|---|---|---|
| 10 | `Sales` | Sales Department | `192.168.10.0/24` | `192.168.10.1` |
| 20 | `HR` | Human Resources | `192.168.20.0/24` | `192.168.20.1` |
| 30 | `IT` | IT Department | `192.168.30.0/24` | `192.168.30.1` |
| 99 | `Management` | Switch Management SVIs | `192.168.99.0/24` | `192.168.99.1` |
| 999 | `Native` | Unused Native VLAN (Best Practice) | — | — |

---

## Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway | VLAN / Role |
|---|---|---|---|---|---|
| `R1` | `Gig0/0/0.10` | `192.168.10.1` | `255.255.255.0` | N/A | VLAN 10 (Sales) |
| `R1` | `Gig0/0/0.20` | `192.168.20.1` | `255.255.255.0` | N/A | VLAN 20 (HR) |
| `R1` | `Gig0/0/0.30` | `192.168.30.1` | `255.255.255.0` | N/A | VLAN 30 (IT) |
| `R1` | `Gig0/0/0.99` | `192.168.99.1` | `255.255.255.0` | N/A | VLAN 99 (Management) |
| `DSW1` | `VLAN 99` (SVI) | `192.168.99.10` | `255.255.255.0` | `192.168.99.1` | Distribution Switch |
| `S1` | `VLAN 99` (SVI) | `192.168.99.11` | `255.255.255.0` | `192.168.99.1` | Access Switch (Floor 1) |
| `S2` | `VLAN 99` (SVI) | `192.168.99.12` | `255.255.255.0` | `192.168.99.1` | Access Switch (Floor 2) |
| `PC1` | `FastEthernet0` | `192.168.10.11` | `255.255.255.0` | `192.168.10.1` | VLAN 10 (Sales) — `S1 Fa0/1` |
| `PC2` | `FastEthernet0` | `192.168.20.11` | `255.255.255.0` | `192.168.20.1` | VLAN 20 (HR) — `S1 Fa0/2` |
| `PC3` | `FastEthernet0` | `192.168.30.11` | `255.255.255.0` | `192.168.30.1` | VLAN 30 (IT) — `S1 Fa0/3` |
| `PC4` | `FastEthernet0` | `192.168.10.12` | `255.255.255.0` | `192.168.10.1` | VLAN 10 (Sales) — `S2 Fa0/1` |
| `PC5` | `FastEthernet0` | `192.168.20.12` | `255.255.255.0` | `192.168.20.1` | VLAN 20 (HR) — `S2 Fa0/2` |
| `PC6` | `FastEthernet0` | `192.168.30.12` | `255.255.255.0` | `192.168.30.1` | VLAN 30 (IT) — `S2 Fa0/3` |

---

## Configuration Tasks

1. **Basic Device Hardening:** Configured hostnames, `no ip domain-lookup`, encrypted `enable secret`, `service password-encryption`, and MOTD banners on `R1`, `DSW1`, `S1`, and `S2`.
2. **VLAN Creation:** Created VLANs `10 (Sales)`, `20 (HR)`, `30 (IT)`, `99 (Management)`, and `999 (Native)` across all three switches (`DSW1`, `S1`, `S2`).
3. **Access Port Assignment:** Configured `Fa0/1–Fa0/3` on `S1` and `S2` as static access ports assigned to VLANs `10`, `20`, and `30` with descriptive port labels.
4. **802.1Q Trunking & Security:** Configured static trunks on `DSW1` (`Gig0/1`, `Fa0/1`, `Fa0/2`) and `S1`/`S2` (`Fa0/24`) with:
   - `switchport mode trunk`
   - `switchport trunk native vlan 999`
   - `switchport trunk allowed vlan 10,20,30,99`
   - `switchport nonegotiate` (disabled DTP)
5. **Switch Management SVIs:** Configured `interface vlan 99` and `ip default-gateway 192.168.99.1` on `DSW1`, `S1`, and `S2`.
6. **Router-on-a-Stick (ROAS):** Enabled `R1 Gig0/0/0` and configured 802.1Q subinterfaces `.10`, `.20`, `.30`, and `.99` as default gateways for each VLAN.

---

## Verification

| Test | Source | Target | Purpose | Result |
|---|---|---|---|---|
| VLAN Assignment | `S1` | `show vlan brief` | Verify VLANs and access port mappings | Pass |
| Trunk Status | `DSW1` | `show interfaces trunk` | Verify 802.1Q trunks, Native VLAN 999, Allowed VLANs | Pass |
| ROAS Subinterfaces | `R1` | `show ip interface brief` / `show ip route connected` | Verify subinterfaces `up/up` and connected routes | Pass |
| Intra-VLAN across Trunks | `PC1` (`192.168.10.11`) | `PC4` (`192.168.10.12`) | Same VLAN (`10`) across `S1 → DSW1 → S2` | Pass |
| Inter-VLAN (Same Switch) | `PC1` (`192.168.10.11`) | `PC2` (`192.168.20.11`) | Routed VLAN `10 → 20` via `R1` | Pass |
| Inter-VLAN (Cross-Switch) | `PC1` (`192.168.10.11`) | `PC6` (`192.168.30.12`) | Routed VLAN `10 → 30` across full topology | Pass |
| Management SVI Access | `PC1` (`192.168.10.11`) | `DSW1` / `S1` / `S2` (`192.168.99.10–12`) | Verify remote reachability to all switch SVIs | Pass |

### Verification Screenshots

**1. S1 VLAN Assignments (`show vlan brief`)**
![S1 VLANs](screenshots/verify-s1-vlans.png)

**2. DSW1 802.1Q Trunks (`show interfaces trunk`)**
![DSW1 Trunks](screenshots/verify-dsw1-trunks.png)

**3. R1 Router-on-a-Stick Subinterfaces & Connected Routes**
![R1 ROAS](screenshots/verify-r1-roas.png)

**4. End-to-End Intra-VLAN, Inter-VLAN & SVI Ping Tests**
![Inter-VLAN Ping Verification](screenshots/verify-intervlan-ping.png)

![Inter-VLAN Ping Verification](screenshots/verify-intervlan-ping(2).png)

---

## Project Files

| File | Description |
|---|---|
| [vlans-trunking-roas.pkt](vlans-trunking-roas.pkt) | Cisco Packet Tracer lab file |
| [topology.png](topology.png) | Logical network topology diagram |
| [configs/R1-running-config.txt](configs/R1-running-config.txt) | Full running configuration of `R1` |
| [configs/DSW1-running-config.txt](configs/DSW1-running-config.txt) | Full running configuration of `DSW1` |
| [configs/S1-running-config.txt](configs/S1-running-config.txt) | Full running configuration of `S1` |
| [configs/S2-running-config.txt](configs/S2-running-config.txt) | Full running configuration of `S2` |

---

## Skills Demonstrated

- Hierarchical network design (Distribution + Access layers)
- VLAN creation, naming, and access port assignment
- IEEE 802.1Q trunking, allowed VLAN pruning, Native VLAN hardening, and DTP disabling
- Inter-VLAN routing using Router-on-a-Stick (802.1Q subinterfaces)
- Switch Virtual Interface (SVI) management and default gateway configuration
- CLI verification and end-to-end connectivity testing

> **Note:** All passwords and credentials in these configuration files are for lab/educational purposes only and are not used in production environments.
