# Project 02 — Subnetting & IP Addressing Plan (VLSM)

![Cisco Packet Tracer](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco)
![Level](https://img.shields.io/badge/Level-Beginner-brightgreen?style=flat-square)

## Overview

This lab designs and implements an efficient **Variable Length Subnet Masking (VLSM)** addressing plan for a multi-site enterprise network consisting of a Headquarters (HQ) and two branch offices connected in a full-mesh WAN triangle. Starting from a single Class C block (`192.168.20.0/24`), subnets are allocated from largest to smallest to minimize IP address waste while reserving space for future expansion.

> **Note:** End-to-end routing between remote LANs is intentionally out of scope for this lab and will be implemented in Project 05 (Static & Default Routing). All directly connected LANs, switch SVIs, and point-to-point WAN links are fully verified.

---

## Topology

![Network Topology](topoloogy.png)

**Devices:**
- 3 × Cisco ISR4331 Routers (`R1`, `R2`, `R3`) — equipped with `GLC-TE` SFP modules to enable `GigabitEthernet0/0/2`
- 3 × Cisco Catalyst 2960 Switches (`S1`, `S2`, `S3`)
- 6 × End-User PCs (`PC0`–`PC5`)

---

## VLSM Subnetting Plan (`192.168.20.0/24`)

| Subnet | Hosts Needed | Prefix | Subnet Mask | Usable Hosts | Network ID | Usable Range | Broadcast |
|---|---:|---|---|---:|---|---|---|
| **HQ LAN** | 100 | `/25` | `255.255.255.128` | 126 | `192.168.20.0` | `.1 – .126` | `.127` |
| **Branch 1 LAN** | 50 | `/26` | `255.255.255.192` | 62 | `192.168.20.128` | `.129 – .190` | `.191` |
| **Branch 2 LAN** | 25 | `/27` | `255.255.255.224` | 30 | `192.168.20.192` | `.193 – .222` | `.223` |
| **WAN1 (R1–R2)** | 2 | `/30` | `255.255.255.252` | 2 | `192.168.20.224` | `.225 – .226` | `.227` |
| **WAN2 (R2–R3)** | 2 | `/30` | `255.255.255.252` | 2 | `192.168.20.228` | `.229 – .230` | `.231` |
| **WAN3 (R1–R3)** | 2 | `/30` | `255.255.255.252` | 2 | `192.168.20.232` | `.233 – .234` | `.235` |
| **Reserved** | — | — | — | — | `192.168.20.236 – .255` | *(20 IPs available for growth)* | — |

---

## Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| **R1 (HQ)** | `G0/0/0` | `192.168.20.1` | `255.255.255.128` | — |
| **R1 (HQ)** | `G0/0/1` | `192.168.20.225` | `255.255.255.252` | — |
| **R1 (HQ)** | `G0/0/2` | `192.168.20.233` | `255.255.255.252` | — |
| **R2 (Branch 1)** | `G0/0/0` | `192.168.20.129` | `255.255.255.192` | — |
| **R2 (Branch 1)** | `G0/0/1` | `192.168.20.226` | `255.255.255.252` | — |
| **R2 (Branch 1)** | `G0/0/2` | `192.168.20.229` | `255.255.255.252` | — |
| **R3 (Branch 2)** | `G0/0/0` | `192.168.20.193` | `255.255.255.224` | — |
| **R3 (Branch 2)** | `G0/0/1` | `192.168.20.234` | `255.255.255.252` | — |
| **R3 (Branch 2)** | `G0/0/2` | `192.168.20.230` | `255.255.255.252` | — |
| **S1 (HQ)** | `VLAN 1` | `192.168.20.126` | `255.255.255.128` | `192.168.20.1` |
| **S2 (Branch 1)** | `VLAN 1` | `192.168.20.190` | `255.255.255.192` | `192.168.20.129` |
| **S3 (Branch 2)** | `VLAN 1` | `192.168.20.222` | `255.255.255.224` | `192.168.20.193` |
| **PC0 / PC1** | `NIC` | `192.168.20.10` / `.11` | `255.255.255.128` | `192.168.20.1` |
| **PC2 / PC3** | `NIC` | `192.168.20.130` / `.131` | `255.255.255.192` | `192.168.20.129` |
| **PC4 / PC5** | `NIC` | `192.168.20.194` / `.195` | `255.255.255.224` | `192.168.20.193` |

---

## Configuration Tasks

1. **VLSM Design:** Calculated non-overlapping subnets from `192.168.20.0/24` ordered from largest host requirement (`/25`) down to point-to-point WAN links (`/30`).
2. **Physical Cabling & Hardware Modules:** Installed `GLC-TE` copper SFP transceivers on ISR4331 routers to activate `G0/0/2`, connected router-to-router WAN links with Crossover cables, and LAN links with Straight-Through cables.
3. **Router Configuration (`R1`, `R2`, `R3`):** Configured hostnames, `no ip domain-lookup`, encrypted `enable secret`, console security with `logging synchronous`, MOTD banners, interface descriptions, and VLSM IP addresses.
4. **Switch Management (`S1`, `S2`, `S3`):** Assigned the last usable host IP in each LAN subnet to `interface vlan 1` along with the corresponding `ip default-gateway`.
5. **End-Device Addressing:** Configured static IP addresses, subnet masks, and default gateways on `PC0`–`PC5`.
6. **Persistence:** Saved all running configurations to NVRAM (`write memory`).

---

## Verification

| Test | Source | Target | Command | Result |
|---|---|---|---|---|
| Interface Status | `R1`, `R2`, `R3` | All 3 Gigabit interfaces | `show ip interface brief` | `up / up`|
| WAN1 Connectivity | `R1` | `R2` (`192.168.20.226`) | `ping 192.168.20.226` | Success |
| WAN3 Connectivity | `R1` | `R3` (`192.168.20.234`) | `ping 192.168.20.234` | Success |
| WAN2 Connectivity | `R2` | `R3` (`192.168.20.230`) | `ping 192.168.20.230` | Success |
| HQ LAN & SVI | `PC1` | `R1` (`.1`) & `S1` (`.126`) | `ping` | Success |
| Branch 1 LAN & SVI | `PC3` | `R2` (`.129`) & `S2` (`.190`) | `ping` | Success |
| Branch 2 LAN & SVI | `PC5` | `R3` (`.193`) & `S3` (`.222`) | `ping` | Success |

### Verification Screenshots

**R1 Interfaces & WAN1/WAN3 Pings:**
![R1 Verification](verify-r1-wan.png)

**R2 Interfaces & WAN2 Ping:**
![R2 Verification](verify-r2-wan.png)

**PC to Gateway & Switch SVI Ping:**
![PC Ping Verification](verify-pc-ping.png)

---

## Repository Files

| File | Description |
|---|---|
| [`vlsm.pkt`](vlsm.pkt) | Cisco Packet Tracer lab file |
| [`topology.png`](topoloogy.png) | Full network topology diagram |
| [`verify-r1-wan.png`](verify-r1-wan.png) | R1 interface status and WAN1/WAN3 ping results |
| [`verify-r2-wan.png`](verify-r2-wan.png) | R2 interface status and WAN2 ping results |
| [`verify-pc-ping.png`](verify-pc-ping.png) | End-device ping to default gateway and switch SVI |
| [`configs/R1-running-config.txt`](configs/R1-running-config.txt) | R1 running configuration |
| [`configs/R2-running-config.txt`](configs/R2-running-config.txt) | R2 running configuration |
| [`configs/R3-running-config.txt`](configs/R3-running-config.txt) | R3 running configuration |
| [`configs/S1-running-config.txt`](configs/S1-running-config.txt) | S1 running configuration |
| [`configs/S2-running-config.txt`](configs/S2-running-config.txt) | S2 running configuration |
| [`configs/S3-running-config.txt`](configs/S3-running-config.txt) | S3 running configuration |

---

## Skills Demonstrated

- IPv4 Subnetting & Variable Length Subnet Masking (VLSM)
- Efficient IP space utilization and reserving address blocks for scalability
- Point-to-point `/30` WAN link addressing
- Cisco ISR4331 hardware module configuration (`GLC-TE` SFP) and cabling selection
- Switch Virtual Interface (SVI) management IP and default gateway setup
- Basic Cisco IOS hardening and Layer 3 connectivity verification

> **Security Note:** All passwords and credentials used in this lab are for educational/simulation purposes only and should never be used in production environments.
