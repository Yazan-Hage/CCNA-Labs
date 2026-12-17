# Project 07 — Multi-Area OSPF (OSPFv2) Enterprise Network

![Cisco Packet Tracer](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-049FD9?style=for-the-badge&logo=cisco&logoColor=white)
![Level](https://img.shields.io/badge/Level-Advanced-EF4444?style=for-the-badge)
![Topics](https://img.shields.io/badge/Topics-Multi--Area%20OSPF%20%7C%20DR%2FBDR%20%7C%20Summarization%20%7C%20MD5%20Auth%20%7C%20Failover-orange?style=for-the-badge)

## Overview

This lab implements a scalable, hardened **Enterprise Multi-Area OSPFv2 (`Process ID 10`)** architecture spanning a central **Backbone (`Area 0`)**, two branch areas (**`Area 1`** and **`Area 2`**), and an external **ISP** uplink across six Cisco ISR 4331 routers (`ISP-R`, `Edge-R1`, `ABR-1`, `ABR-2`, `R-A1`, `R-A2`), three Catalyst 2960-24TT switches (`BB-SW`, `S-A1`, `S-A2`), four workstations (`PC1`–`PC4`), and a simulated public server (`Internet-Server`).

Rather than relying on basic single-area OSPF defaults, the design applies production-grade OSPF engineering practices: **explicit Router-IDs with Loopback interfaces**, **deterministic DR/BDR election** on a Backbone Broadcast Multi-Access segment (`BB-SW`), **Point-to-Point network types** on `/30` transit links and department Loopbacks, **Inter-Area Route Summarization (`O IA`)** at both ABRs, **OSPF MD5 Authentication** across `Area 0`, **Reference Bandwidth scaling (`10 Gbps`)** combined with **manual OSPF Cost tuning (`Cost 200`)** for automatic WAN failover, **default Passive Interfaces (`passive-interface default`)**, and **dynamic Default Route injection (`O*E2 0.0.0.0/0`)** from the ASBR.

---

## Topology

![Network Topology](screenshots/topology.png)

**Design Highlights:**
- **External ISP Edge (`ISP-R` ↔ `Edge-R1`):** `ISP-R` sits outside the OSPF domain, hosting a simulated public web server (`203.0.113.10/24`) and public DNS loopback (`8.8.8.8/32`). `Edge-R1` acts as the **ASBR**, forwarding Internet-bound traffic via a static default route and injecting `O*E2 0.0.0.0/0` into OSPF via `default-information originate`.
- **Hardened Backbone (`Area 0` — MD5 Authenticated):** All Area 0 adjacencies are protected with `area 0 authentication message-digest` (`Key ID 1`). Primary inter-area transit runs over the `BB-SW` multi-access segment (`10.0.0.0/29`, Gigabit auto-cost `10`), with deterministic election placing `Edge-R1` as **DR** (`priority 200`), `ABR-1` as **BDR** (`priority 150`), and `ABR-2` as **DROTHER** (`priority 50`).
- **Redundant Backup WANs & Automatic Failover:** Direct point-to-point GigabitEthernet links (`10.0.0.8/30` and `10.0.0.12/30`) connect `Edge-R1` to `ABR-1` and `ABR-2` with an explicit **`ip ospf cost 200`**, remaining standby under normal operation and seamlessly taking over when a primary `BB-SW` link fails.
- **Hierarchical Branch Areas & Route Summarization (`Area 1` & `Area 2`):** Each branch separates its **ABR** (`ABR-1`, `ABR-2`) from its internal branch router (`R-A1`, `R-A2`). Contiguous `/24` subnets in each branch (`172.16.0.0/24–3.0/24` and `172.16.4.0/24–7.0/24`) are summarized at the ABRs into single **`O IA` `/22`** routes (`172.16.0.0/22` and `172.16.4.0/22`).

---

## OSPF Architecture & Summarization Plan (Process ID `10`)

| Area / Domain | Routers & Roles | Router-ID (`Lo0`) | Key OSPF Features |
|---|---|---|---|
| **External (No OSPF)** | `ISP-R` (ISP) | — (`Lo0: 8.8.8.8`) | Static return summaries (`172.16.0.0/21`, `10.0.0.0/8`) to `Edge-R1` |
| **`Area 0` (Backbone)** | `Edge-R1` (**ASBR / DR**)<br>`ABR-1` (**ABR / BDR**)<br>`ABR-2` (**ABR / DROTHER**) | `1.1.1.1`<br>`2.2.2.2`<br>`3.3.3.3` | MD5 Auth (`area 0 authentication message-digest`), Ref-BW `10000 Mbps`, DR/BDR priorities (`200` / `150` / `50`), Primary `BB-SW` (`Cost 10`) + Backup WANs (`P2P`, `Cost 200`), `default-information originate` on `Edge-R1` |
| **`Area 1` (Branch 1)** | `ABR-1` (**ABR**)<br>`R-A1` (**Internal**) | `2.2.2.2`<br>`4.4.4.4` | P2P transit (`10.1.0.0/30`), `passive-interface default`, `area 1 range 172.16.0.0 255.255.252.0` summarizing `172.16.0–3.0/24` into `O IA 172.16.0.0/22` |
| **`Area 2` (Branch 2)** | `ABR-2` (**ABR**)<br>`R-A2` (**Internal**) | `3.3.3.3`<br>`5.5.5.5` | P2P transit (`10.2.0.0/30`), `passive-interface default`, `area 2 range 172.16.4.0 255.255.252.0` summarizing `172.16.4–7.0/24` into `O IA 172.16.4.0/22` |

---

## Addressing Table

| Device | Interface | IP Address | Subnet Mask | OSPF Area / Role |
|---|---|---|---|---|
| `ISP-R` | `Serial0/1/0` | `209.165.200.225` | `255.255.255.252` | External WAN to `Edge-R1` (Outside OSPF) |
| `ISP-R` | `Gig0/0/0` | `203.0.113.1` | `255.255.255.0` | Public Server LAN Gateway |
| `ISP-R` | `Loopback0` | `8.8.8.8` | `255.255.255.255` | Simulated Public DNS |
| `Internet-Server` | `FastEthernet0` | `203.0.113.10` | `255.255.255.0` | GW: `203.0.113.1` (Public Server) |
| `Edge-R1` | `Serial0/1/0` | `209.165.200.226` | `255.255.255.252` | External Uplink to `ISP-R` (DCE, Outside OSPF) |
| `Edge-R1` | `Gig0/0/0` | `10.0.0.1` | `255.255.255.248` | `Area 0` Primary (`BB-SW`) — Priority `200` (**DR**), MD5 |
| `Edge-R1` | `Gig0/0/1` | `10.0.0.9` | `255.255.255.252` | `Area 0` Backup WAN 1 to `ABR-1` (`P2P`, `Cost 200`), MD5 |
| `Edge-R1` | `Gig0/0/2` | `10.0.0.13` | `255.255.255.252` | `Area 0` Backup WAN 2 to `ABR-2` (`P2P`, `Cost 200`), MD5 |
| `Edge-R1` | `Loopback0` | `1.1.1.1` | `255.255.255.255` | `Area 0` Router-ID (Passive) |
| `ABR-1` | `Gig0/0/0` | `10.0.0.2` | `255.255.255.248` | `Area 0` Primary (`BB-SW`) — Priority `150` (**BDR**), MD5 |
| `ABR-1` | `Gig0/0/1` | `10.0.0.10` | `255.255.255.252` | `Area 0` Backup WAN 1 to `Edge-R1` (`P2P`, `Cost 200`), MD5 |
| `ABR-1` | `Gig0/0/2` | `10.1.0.1` | `255.255.255.252` | `Area 1` Transit P2P to `R-A1` |
| `ABR-1` | `Loopback0` | `2.2.2.2` | `255.255.255.255` | `Area 0` Router-ID (Passive) |
| `ABR-2` | `Gig0/0/0` | `10.0.0.3` | `255.255.255.248` | `Area 0` Primary (`BB-SW`) — Priority `50` (**DROTHER**), MD5 |
| `ABR-2` | `Gig0/0/1` | `10.0.0.14` | `255.255.255.252` | `Area 0` Backup WAN 2 to `Edge-R1` (`P2P`, `Cost 200`), MD5 |
| `ABR-2` | `Gig0/0/2` | `10.2.0.1` | `255.255.255.252` | `Area 2` Transit P2P to `R-A2` |
| `ABR-2` | `Loopback0` | `3.3.3.3` | `255.255.255.255` | `Area 0` Router-ID (Passive) |
| `BB-SW` | `Vlan1` | `10.0.0.6` | `255.255.255.248` | GW: `10.0.0.1` (Backbone Switch Management) |
| `R-A1` | `Gig0/0/0` | `10.1.0.2` | `255.255.255.252` | `Area 1` Transit P2P to `ABR-1` |
| `R-A1` | `Gig0/0/1` | `172.16.0.1` | `255.255.255.0` | `Area 1` LAN 1 Gateway (`S-A1`, Passive) |
| `R-A1` | `Loopback0` | `4.4.4.4` | `255.255.255.255` | `Area 1` Router-ID (Passive) |
| `R-A1` | `Lo1` / `Lo2` / `Lo3` | `172.16.1.1` / `.2.1` / `.3.1` | `255.255.255.0` | `Area 1` Dept Subnets (`P2P`, Passive — Summarized) |
| `S-A1` | `Vlan1` | `172.16.0.2` | `255.255.255.0` | GW: `172.16.0.1` (Area 1 Switch) |
| `PC1` / `PC2` | `FastEthernet0` | `172.16.0.10` / `.11` | `255.255.255.0` | GW: `172.16.0.1` (`Area 1` LAN) |
| `R-A2` | `Gig0/0/0` | `10.2.0.2` | `255.255.255.252` | `Area 2` Transit P2P to `ABR-2` |
| `R-A2` | `Gig0/0/1` | `172.16.4.1` | `255.255.255.0` | `Area 2` LAN 1 Gateway (`S-A2`, Passive) |
| `R-A2` | `Loopback0` | `5.5.5.5` | `255.255.255.255` | `Area 2` Router-ID (Passive) |
| `R-A2` | `Lo1` / `Lo2` / `Lo3` | `172.16.5.1` / `.6.1` / `.7.1` | `255.255.255.0` | `Area 2` Dept Subnets (`P2P`, Passive — Summarized) |
| `S-A2` | `Vlan1` | `172.16.4.2` | `255.255.255.0` | GW: `172.16.4.1` (Area 2 Switch) |
| `PC3` / `PC4` | `FastEthernet0` | `172.16.4.10` / `.11` | `255.255.255.0` | GW: `172.16.4.1` (`Area 2` LAN) |

---

## Configuration Tasks

1. **Device Hardening:** Configured hostnames, `no ip domain-lookup`, `service password-encryption`, encrypted `enable secret`, MOTD banners, and shut down all unused router/switch ports across all 9 network devices.
2. **Switch Access Security & PortFast:** Enabled `spanning-tree portfast` on `BB-SW` (`Fa0/1–3`) for rapid OSPF backbone convergence, and enforced `spanning-tree portfast` + `spanning-tree bpduguard enable` on all end-host ports across `S-A1` and `S-A2`.
3. **Multi-Area OSPF Core (`Process ID 10`):** Assigned explicit Router-IDs (`1.1.1.1`–`5.5.5.5`), scaled `auto-cost reference-bandwidth 10000` (10 Gbps) uniformly on all 5 OSPF routers, and applied `ip ospf network point-to-point` on all `/30` Ethernet transit links and branch Loopbacks (`Lo1–Lo3`) to advertise clean `/24` prefixes without unnecessary DR elections.
4. **DR/BDR Election & Path Cost Engineering:** Set `ip ospf priority` (`200` / `150` / `50`) on the `Area 0` broadcast segment (`10.0.0.0/29`) and configured `ip ospf cost 200` on both ends of `Backup WAN 1` (`10.0.0.8/30`) and `Backup WAN 2` (`10.0.0.12/30`) to prefer `BB-SW` (`Cost 10`) as primary with instant automatic failover.
5. **OSPF Security (`MD5` & `Passive Interfaces`):** Enabled `area 0 authentication message-digest` with `ip ospf message-digest-key 1 md5 OSPF_BB_KEY` across all Backbone interfaces, and applied `passive-interface default` with selective `no passive-interface` on OSPF transit links only.
6. **Inter-Area Summarization & Default Route Injection:** Configured `area 1 range 172.16.0.0 255.255.252.0` on `ABR-1` and `area 2 range 172.16.4.0 255.255.252.0` on `ABR-2`, paired with `default-information originate` on `Edge-R1` to distribute `O*E2 0.0.0.0/0` across all areas, and return summary routes on `ISP-R`.

---

## Verification

| Test | Source | Target / Command | Verified Outcome | Result |
|---|---|---|---|---|
| Backbone Neighbors, DR/BDR & MD5 | `Edge-R1` | `show ip ospf neighbor` & `show ip ospf interface gi0/0/0` | 4 `FULL` adjacencies (`BDR 2.2.2.2`, `DROTHER 3.3.3.3`, 2 P2P `FULL/-`), `State DR`, `Priority 200`, `Cost 10`, MD5 Key ID `1` enabled | Pass |
| ABR Multi-Area & Summarization | `ABR-1` | `show ip ospf neighbor` & `show ip route ospf` | Area 0 & Area 1 `FULL` neighbors; Area 1 `/24` intra-area `O` routes; single `O IA 172.16.4.0/22` for Area 2; `O*E2 0.0.0.0/0` default route | Pass |
| Internal Router Table & Passive Ports | `R-A1` | `show ip route ospf` & `show ip protocols` | Single summarized `O IA 172.16.4.0/22` (`[110/31]`), `O*E2 0.0.0.0/0`, and `Gig0/0/1` + `Lo0–Lo3` listed as Passive Interfaces | Pass |
| Inter-Area & Internet Reachability | `PC1` (Area 1) | `ping 172.16.4.10`, `172.16.7.1`, `203.0.113.10`, `8.8.8.8` | 100% end-to-end reachability across Area 1 → Area 0 → Area 2 (including summarized `Lo3`) and external ISP targets | Pass |
| Normal Primary Path Trace | `PC1` (Area 1) | `tracert 8.8.8.8` | Primary path via `BB-SW` (`Cost 10`): `172.16.0.1` → `10.1.0.1` → **`10.0.0.1`** (`Edge-R1`) → `8.8.8.8` | Pass |
| Automatic Backup WAN Failover | `PC1` (`ABR-1 Gi0/0/0` shut) | `ping 8.8.8.8`, `tracert 8.8.8.8`, `tracert 172.16.4.10` | Instant OSPF reroute over Backup WAN 1 (`Cost 200`): hop 3 shifts from `10.0.0.1` to **`10.0.0.9`** (`Edge-R1`), reaching both `8.8.8.8` and `PC3` via `10.0.0.9` → `10.0.0.3` | Pass |

### Verification Screenshots

**1. Backbone Adjacencies, DR/BDR Election & MD5 Authentication (`Edge-R1`)**
![Edge-R1 OSPF Neighbors, DR, and MD5 Auth](screenshots/verify-ospf-neighbors-dr-md5.png)

**2. ABR Multi-Area Neighbors, Intra-Area vs Summarized `O IA` & `O*E2` Default Route (`ABR-1`)**
![ABR-1 Summarization and Routing Table](screenshots/verify-abr1-summarization.png)

**3. Area 1 Internal Router OSPF Table — Summarized `O IA 172.16.4.0/22` & `O*E2` (`R-A1`)**
![R-A1 OSPF Routing Table](screenshots/verify-ra1-routing-passive.png)

**4. Passive Interfaces Verification (`R-A1#show ip protocols`)**
![R-A1 Passive Interfaces](screenshots/verify-ra1-routing-passive%20(2).png)

**5. Inter-Area & Public Server Reachability (`PC1` → `PC3`, `R-A2 Lo3`, `Internet-Server`)**
![Normal Inter-Area Connectivity](screenshots/verify-connectivity-normal.png)

**6. Public DNS Reachability & Normal Primary Path Trace (`PC1` → `8.8.8.8` via `10.0.0.1`)**
![Normal DNS Ping and Tracert](screenshots/verify-connectivity-normal(2).png)

**7. Automatic OSPF Failover to Backup WAN 1 (`ABR-1 Gi0/0/0` Down — Reroutes via `10.0.0.9`)**
![Backup WAN Failover Verification](screenshots/verify-failover-backup-wan.png)

---

## Project Files

| File | Description |
|---|---|
| [Project07-OSPF-Single-Multi-Area.pkt](Project07-OSPF-Single-Multi-Area.pkt) | Cisco Packet Tracer lab file |
| [screenshots/topology.png](screenshots/topology.png) | Logical Multi-Area OSPF topology diagram |
| [configs/ISP-R-running-config.txt](configs/ISP-R-running-config.txt) | Full running configuration of `ISP-R` (External ISP) |
| [configs/Edge-R1-running-config.txt](configs/Edge-R1-running-config.txt) | Full running configuration of `Edge-R1` (ASBR / Area 0 DR) |
| [configs/ABR-1-running-config.txt](configs/ABR-1-running-config.txt) | Full running configuration of `ABR-1` (Area 0/1 ABR / BDR) |
| [configs/ABR-2-running-config.txt](configs/ABR-2-running-config.txt) | Full running configuration of `ABR-2` (Area 0/2 ABR / DROTHER) |
| [configs/R-A1-running-config.txt](configs/R-A1-running-config.txt) | Full running configuration of `R-A1` (Area 1 Internal Router) |
| [configs/R-A2-running-config.txt](configs/R-A2-running-config.txt) | Full running configuration of `R-A2` (Area 2 Internal Router) |
| [configs/BB-SW-running-config.txt](configs/BB-SW-running-config.txt) | Full running configuration of `BB-SW` (Area 0 Backbone Switch) |
| [configs/S-A1-running-config.txt](configs/S-A1-running-config.txt) | Full running configuration of `S-A1` (Area 1 Access Switch) |
| [configs/S-A2-running-config.txt](configs/S-A2-running-config.txt) | Full running configuration of `S-A2` (Area 2 Access Switch) |

---

## Skills Demonstrated

- Multi-Area OSPFv2 hierarchical architecture (`Area 0` Backbone + `Area 1` / `Area 2` branch areas)
- Explicit Router-ID assignment, Loopback simulation, and Point-to-Point OSPF network type optimization
- Deterministic DR/BDR election control (`ip ospf priority`) on multi-access broadcast segments
- Inter-Area Route Summarization (`area range`) producing compact `O IA` routing tables
- OSPF metric engineering (`auto-cost reference-bandwidth 10000` + `ip ospf cost`) and automated WAN failover verification
- Control-plane security using OSPF MD5 area authentication and `passive-interface default`
- ASBR external default route propagation (`default-information originate` → `O*E2 0.0.0.0/0`) and end-to-end troubleshooting

> **Note:** All passwords and credentials in these configuration files are for lab/educational purposes only and are not used in production environments.
