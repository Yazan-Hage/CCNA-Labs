# Project 05 — Static & Default Routing (3 Branches + ISP)

![Cisco Packet Tracer](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-049FD9?style=for-the-badge&logo=cisco&logoColor=white)
![Level](https://img.shields.io/badge/Level-Intermediate-F59E0B?style=for-the-badge)
![Topics](https://img.shields.io/badge/Topics-Static%20%7C%20Floating%20%7C%20Default%20%7C%20Summary%20Routing-orange?style=for-the-badge)

## Overview

This lab implements a **redundant 3-branch enterprise WAN topology** (`HQ`, `Branch 1`, `Branch 2`) interconnected in a **full-mesh Layer 3 triangle** with external Internet connectivity via a simulated **ISP** router across four Cisco ISR 4331 routers (`R1`, `R2`, `R3`, `ISP`) and three Catalyst 2960-24TT switches (`S1`, `S2`, `S3`).

The design demonstrates all core CCNA static routing architectures working together without dynamic routing protocols: **Primary Static Routes**, **Floating Static Routes (`AD = 5`)** for automatic WAN failover across all three inter-branch links, **Default Static Routes (`0.0.0.0/0`)** for Internet breakout and stub branch forwarding, **Manual Route Summarization (`192.168.0.0/22`)** on the ISP router, and a **`Null0` discard route** on `R1` to prevent routing loops for unassigned address space.

---

## Topology

![Network Topology](screenshots/topology.png)

**Design Highlights:**
- **Full-Mesh Branch WAN (`R1`, `R2`, `R3`):** Three Cisco ISR 4331 routers interconnected via point-to-point `/30` GigabitEthernet WAN links (`WAN1`, `WAN2`, `WAN3`), ensuring every branch has a direct primary link and an alternate backup path through the third branch.
- **Internet Edge (`R1` ↔ `ISP`):** `R1 (HQ)` connects to `ISP` over a Serial WAN uplink (`Serial0/1/0`, `NIM-2T`), forwarding all external traffic via a default route (`0.0.0.0/0`) toward a simulated public web server (`203.0.113.10/24`) and public DNS loopback (`8.8.8.8/32`).
- **Contiguous Summarizable IP Space:** All internal WANs (`192.168.0.0/24`) and branch LANs (`192.168.1.0/24`, `192.168.2.0/24`, `192.168.3.0/24`) fall cleanly inside a single **`192.168.0.0/22`** supernet, allowing the ISP to reach the entire enterprise with **one summary static route**.
- **Loop-Free Failover Architecture:** Primary inter-branch static routes bind directly to their outgoing WAN interfaces (avoiding recursive lookup against `0.0.0.0/0` and `Null0`), while backup floating static routes (`AD = 5`) use next-hop IP addresses so failover activates immediately upon link loss.

---

## Routing Design Plan

| Router | Route Type | Destination | Next-Hop / Exit Interface | AD | Purpose |
|---|---|---|---|---|---|
| `R1` | Default Static | `0.0.0.0/0` | `209.165.200.225` | `1` | Internet breakout to `ISP` |
| `R1` | Primary Static | `192.168.2.0/24` | `Gig0/0/1` (`WAN1`) | `1` | Direct path to Branch 1 LAN |
| `R1` | Floating Static | `192.168.2.0/24` | `192.168.0.6` (`R3`) | `5` | Backup path to Branch 1 via `R3` |
| `R1` | Primary Static | `192.168.3.0/24` | `Gig0/0/2` (`WAN2`) | `1` | Direct path to Branch 2 LAN |
| `R1` | Floating Static | `192.168.3.0/24` | `192.168.0.2` (`R2`) | `5` | Backup path to Branch 2 via `R2` |
| `R1` | Primary / Floating | `192.168.0.8/30` | `Gig0/0/1` / `192.168.0.6` | `1` / `5` | Reachability to `WAN3` (`R2` ↔ `R3`) |
| `R1` | Discard (Null0) | `192.168.0.0/22` | `Null0` | `1` | Loop prevention for unused summary space |
| `R2` | Default (Primary / Backup) | `0.0.0.0/0` | `192.168.0.1` / `192.168.0.10` | `1` / `5` | Internet via `R1` (failover via `R3`) |
| `R2` | Primary / Floating | `192.168.1.0/24` | `Gig0/0/1` / `192.168.0.10` | `1` / `5` | HQ LAN via `WAN1` (failover via `R3`) |
| `R2` | Primary / Floating | `192.168.3.0/24` | `Gig0/0/2` / `192.168.0.1` | `1` / `5` | Branch 2 LAN via `WAN3` (failover via `R1`) |
| `R3` | Default (Primary / Backup) | `0.0.0.0/0` | `192.168.0.5` / `192.168.0.9` | `1` / `5` | Internet via `R1` (failover via `R2`) |
| `R3` | Primary / Floating | `192.168.1.0/24` | `Gig0/0/1` / `192.168.0.9` | `1` / `5` | HQ LAN via `WAN2` (failover via `R2`) |
| `R3` | Primary / Floating | `192.168.2.0/24` | `Gig0/0/2` / `192.168.0.5` | `1` / `5` | Branch 1 LAN via `WAN3` (failover via `R1`) |
| `ISP` | Summary Static | `192.168.0.0/22` | `209.165.200.226` | `1` | Single return route covering all 3 branches & WANs |

---

## Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway / Role |
|---|---|---|---|---|
| `ISP` | `Gig0/0/0` | `203.0.113.1` | `255.255.255.0` | Public Server LAN Gateway |
| `ISP` | `Serial0/1/0` | `209.165.200.225` | `255.255.255.252` | WAN to `R1` (DCE, `clock rate 128000`) |
| `ISP` | `Loopback0` | `8.8.8.8` | `255.255.255.255` | Simulated Public DNS |
| `R1` | `Gig0/0/0` | `192.168.1.1` | `255.255.255.0` | HQ LAN Gateway |
| `R1` | `Gig0/0/1` | `192.168.0.1` | `255.255.255.252` | `WAN1` to `R2` |
| `R1` | `Gig0/0/2` | `192.168.0.5` | `255.255.255.252` | `WAN2` to `R3` |
| `R1` | `Serial0/1/0` | `209.165.200.226` | `255.255.255.252` | WAN Uplink to `ISP` (DTE) |
| `R2` | `Gig0/0/0` | `192.168.2.1` | `255.255.255.0` | Branch 1 LAN Gateway |
| `R2` | `Gig0/0/1` | `192.168.0.2` | `255.255.255.252` | `WAN1` to `R1` |
| `R2` | `Gig0/0/2` | `192.168.0.9` | `255.255.255.252` | `WAN3` to `R3` |
| `R3` | `Gig0/0/0` | `192.168.3.1` | `255.255.255.0` | Branch 2 LAN Gateway |
| `R3` | `Gig0/0/1` | `192.168.0.6` | `255.255.255.252` | `WAN2` to `R1` |
| `R3` | `Gig0/0/2` | `192.168.0.10` | `255.255.255.252` | `WAN3` to `R2` |
| `S1` | `Vlan1` | `192.168.1.2` | `255.255.255.0` | GW: `192.168.1.1` (HQ Switch) |
| `S2` | `Vlan1` | `192.168.2.2` | `255.255.255.0` | GW: `192.168.2.1` (Branch 1 Switch) |
| `S3` | `Vlan1` | `192.168.3.2` | `255.255.255.0` | GW: `192.168.3.1` (Branch 2 Switch) |
| `PC1` / `PC2` | `FastEthernet0` | `192.168.1.10` / `.11` | `255.255.255.0` | GW: `192.168.1.1` (HQ LAN) |
| `PC3` / `PC4` | `FastEthernet0` | `192.168.2.10` / `.11` | `255.255.255.0` | GW: `192.168.2.1` (Branch 1 LAN) |
| `PC5` / `PC6` | `FastEthernet0` | `192.168.3.10` / `.11` | `255.255.255.0` | GW: `192.168.3.1` (Branch 2 LAN) |
| `Internet-Server` | `FastEthernet0` | `203.0.113.10` | `255.255.255.0` | GW: `203.0.113.1` (Public Server) |

---

## Configuration Tasks

1. **Basic Device Hardening:** Configured hostnames, `no ip domain-lookup`, encrypted `enable secret`, `service password-encryption`, and MOTD banners across all routers (`R1`, `R2`, `R3`, `ISP`) and switches (`S1`, `S2`, `S3`).
2. **WAN & LAN Interface Addressing:** Installed `NIM-2T` serial modules on `R1` and `ISP`, configured `/30` WAN links (`WAN1`, `WAN2`, `WAN3`, and Serial ISP uplink with `clock rate 128000` on DCE), branch `/24` LAN gateways, and `Loopback0` (`8.8.8.8/32`) on `ISP`.
3. **Default Routing (`0.0.0.0/0`):** Configured a default static route on `R1` toward `ISP` (`209.165.200.225`), and redundant primary (`AD = 1`) + floating (`AD = 5`) default routes on `R2` and `R3` toward `R1` with cross-branch failover.
4. **Primary & Floating Inter-Branch Static Routes:** Configured direct interface-bound primary routes (`AD = 1`) paired with next-hop floating backup routes (`AD = 5`) across `R1`, `R2`, and `R3` to guarantee deterministic failover without recursive lookup conflicts.
5. **Summary Static Route & Null0 Loop Prevention:** Configured a single summary route (`192.168.0.0/22`) on `ISP` pointing to `R1`, and added `ip route 192.168.0.0 255.255.252.0 Null0` on `R1` to drop traffic targeting unused subnets inside the summary block.

---

## Verification

| Test | Source | Target | Purpose | Result |
|---|---|---|---|---|
| HQ Routing Table | `R1` | `show ip route` | Verify `S* 0.0.0.0/0`, branch routes, and `Null0` discard route | Pass |
| ISP Summary Route | `ISP` | `show ip route static` | Verify single `S 192.168.0.0/22` route covering all 3 branches | Pass |
| Inter-Branch Reachability | `PC3` (Branch 1) | `PC1` (`192.168.1.10`) & `PC5` (`192.168.3.10`) | Verify end-to-end static routing across all 3 branches | Pass |
| Internet Breakout | `PC3` (Branch 1) | `203.0.113.10` & `8.8.8.8` | Verify default route forwarding + ISP summary return path | Pass |
| Normal Path Trace | `PC3` (Branch 1) | `tracert 8.8.8.8` | Verify direct path: `R2 (192.168.2.1)` → `R1 (192.168.0.1)` → `8.8.8.8` | Pass |
| WAN1 Failover (Floating) | `PC3` (with `R1 Gig0/0/1` shut) | `ping 192.168.1.10` & `tracert 8.8.8.8` | Verify automatic reroute via `R3`: `R2` → `R3 (192.168.0.10)` → `R1 (192.168.0.5)` → `8.8.8.8` | Pass |

### Verification Screenshots

**1. HQ Router Routing Table (`R1#show ip route`)**
![R1 Routing Table](screenshots/verify-r1-routing-table.png)

**2. ISP Summary Static Route (`ISP#show ip route static`)**
![ISP Summary Route](screenshots/verify-isp-summary-route.png)

**3. Inter-Branch & Public Server Connectivity (`PC3` → `HQ`, `Branch 2`, `Internet-Server`)**
![Normal Connectivity Ping](screenshots/verify-connectivity-normal.png)

**4. Public DNS Reachability & Normal Path Trace (`PC3` → `8.8.8.8` via `WAN1`)**
![Normal DNS Ping and Tracert](screenshots/verify-connectivity-normal(2).png)

**5. Automatic Floating Static Route Failover (`WAN1` Down — `PC3` Reroutes via `R3`)**
![Failover Verification](screenshots/verify-failover-floating.png)

---

## Project Files

| File | Description |
|---|---|
| [Project05-Static-Default-Routing.pkt](Project05-Static-Default-Routing.pkt) | Cisco Packet Tracer lab file |
| [screenshots/topology.png](screenshots/topology.png) | Logical network topology diagram |
| [configs/R1-running-config.txt](configs/R1-running-config.txt) | Full running configuration of `R1` (HQ) |
| [configs/R2-running-config.txt](configs/R2-running-config.txt) | Full running configuration of `R2` (Branch 1) |
| [configs/R3-running-config.txt](configs/R3-running-config.txt) | Full running configuration of `R3` (Branch 2) |
| [configs/ISP-running-config.txt](configs/ISP-running-config.txt) | Full running configuration of `ISP` |
| [configs/S1-running-config.txt](configs/S1-running-config.txt) | Full running configuration of `S1` (HQ Switch) |
| [configs/S2-running-config.txt](configs/S2-running-config.txt) | Full running configuration of `S2` (Branch 1 Switch) |
| [configs/S3-running-config.txt](configs/S3-running-config.txt) | Full running configuration of `S3` (Branch 2 Switch) |

---

## Skills Demonstrated

- Multi-branch full-mesh WAN Layer 3 design and point-to-point `/30` addressing
- Static routing, default gateway-of-last-resort (`0.0.0.0/0`), and floating static route failover (`AD = 5`)
- Contiguous IP supernetting and manual route summarization (`192.168.0.0/22`)
- Loop prevention using `Null0` discard routes and avoiding recursive static lookup pitfalls
- Serial WAN configuration (DCE/DTE `clock rate`) and loopback interface simulation
- Path verification and failover troubleshooting using `show ip route`, `ping`, and `tracert`

> **Note:** All passwords and credentials in these configuration files are for lab/educational purposes only and are not used in production environments.
