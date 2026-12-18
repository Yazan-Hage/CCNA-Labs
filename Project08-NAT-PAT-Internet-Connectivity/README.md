# Project 08 — Enterprise NAT, PAT & Internet Connectivity (3-Tier Campus + DMZ + ISP)

![Cisco Packet Tracer](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-049FD9?style=for-the-badge&logo=cisco&logoColor=white)
![Level](https://img.shields.io/badge/Level-Advanced-EF4444?style=for-the-badge)
![Topics](https://img.shields.io/badge/Topics-Static%20NAT%20%7C%20Static%20PAT%20%7C%20Dynamic%20NAT%20%7C%20PAT%20Overload%20%7C%20DMZ%20%7C%20OSPF-orange?style=for-the-badge)

## Overview

This lab implements a production-grade **Enterprise Internet Edge & NAT/PAT Architecture** connecting a **3-tier Hierarchical Campus Network**, an **isolated DMZ (`VLAN 50`)**, and a **realistic simulated Public Internet / ISP** across two Cisco ISR 4331 routers (`ISP-R`, `Edge-R1`), one Catalyst 3560-24PS Layer 3 Core switch (`CORE-SW`), four Catalyst 2960-24TT switches (`ISP-SW`, `DMZ-SW`, `ASW-1`, `ASW-2`), three servers (`Public-DNS-Web`, `DMZ-WEB`, `DMZ-PORTAL`), and seven endpoints (`External-User` + `PC1`–`PC6`).

To replicate real-world Internet routing accurately, **`ISP-R` contains zero routes to any RFC 1918 private subnet** (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) and knows only the organization's assigned `/29` public block (`209.165.201.0/29`) plus the WAN transit link (`209.165.200.224/30`). All four IPv4 NAT/PAT mechanisms — **Static NAT (1-to-1)**, **Static PAT (Port Forwarding)**, **Dynamic NAT Pool**, and **PAT / NAT Overload** — run concurrently on `Edge-R1`, paired with **OSPF (`Area 0`)** default route injection (`O*E2 0.0.0.0/0`), **Null0 anti-loop protection**, and intentional **Management VLAN (`VLAN 99`) Internet isolation**.

---

## Topology

![Network Topology](screenshots/topology.png)

**Design Highlights:**
- **Public Internet / ISP Zone (`ISP-R`, `ISP-SW`, `Public-DNS-Web`, `External-User`):** `ISP-R` simulates a real service provider with `Loopback0 (8.8.8.8/32)` and a single customer route (`209.165.201.0/29 → 209.165.200.226`). `Public-DNS-Web (203.0.113.10)` hosts authoritative public DNS records and a public test portal (`www.isp-public.net`), while `External-User (203.0.113.100)` validates inbound Static NAT and Static PAT reachability.
- **Internet Edge & NAT/PAT Gateway (`Edge-R1` — ISR 4331):** Enforces NAT boundaries (`Gig0/0/0` = `ip nat outside`; `Gig0/0/1` DMZ & `Gig0/0/2` Campus = `ip nat inside`), runs all four NAT/PAT policies simultaneously, injects `O*E2 0.0.0.0/0` into OSPF via `default-information originate`, and drops unused public block traffic via `ip route 209.165.201.0 255.255.255.248 Null0` to prevent WAN routing loops.
- **Isolated DMZ (`DMZ-SW`, `DMZ-WEB`, `DMZ-PORTAL` — `172.16.50.0/24`):** Dedicated `VLAN 50` segment separated from campus user VLANs. Exposes `DMZ-WEB` via 1-to-1 Static NAT (`www.corp-public.com`) and `DMZ-PORTAL` via Static PAT (`portal.corp-public.com:8080 → :80`).
- **3-Tier Internal Campus (`CORE-SW`, `ASW-1`, `ASW-2`):** `CORE-SW` (`3560-24PS`) provides Layer 3 Inter-VLAN SVI routing (`VLANs 10, 20, 30, 99`), acts as the **Rapid PVST+ Root Bridge** (`priority 24576`), peers with `Edge-R1` over a routed P2P `OSPF Area 0` transit (`10.0.0.0/30`), and connects to Floor 1/2 access switches via hardened 802.1Q pruned trunks (`Native VLAN 999`, `switchport nonegotiate`).

---

## NAT / PAT Policy & Public IPv4 Block Plan (`209.165.201.0/29`)

| # | NAT Type | Direction | Inside Local (Private) | Inside Global (Public) | ACL / Pool / Role |
|---|---|---|---|---|---|
| 1 | **Static NAT (1-to-1)** | Inbound & Outbound | `172.16.50.10` (`DMZ-WEB`) | `209.165.201.1` | Public Corporate Website (`www.corp-public.com`) |
| 2 | **Static PAT (Port Forwarding)** | Inbound & Outbound | `172.16.50.20:80` (`DMZ-PORTAL`) | `209.165.201.2:8080` | Partner Portal (`portal.corp-public.com:8080`) |
| 3 | **Dynamic NAT (Pool)** | Outbound | `192.168.20.0/24` (`VLAN 20 — VIP`) | `209.165.201.3 – .4` (`/29`) | ACL `NAT_VIP_ACL` → Pool `VIP_NAT_POOL` (`PC2`, `PC5`) |
| 4 | **PAT / NAT Overload** | Outbound | `192.168.10.0/24` (`Staff`)<br>`192.168.30.0/24` (`IT`) | `Edge-R1 Gig0/0/0`<br>(`209.165.200.226` + Ports) | ACL `NAT_PAT_ACL` → Interface Overload (`PC1, PC3, PC4, PC6`) |
| — | **Reserved / Anti-Loop** | — | — | `209.165.201.5 – .6` | Future expansion; protected by `Null0` summary route |
| — | **Intentionally Excluded** | Internal Only | `192.168.99.0/24` (`VLAN 99 — Mgmt`) | *No NAT Translation* | Switch Management VLAN isolated from public Internet |

---

## Public DNS Records (`Public-DNS-Web — 203.0.113.10`)

| FQDN | Record Type | Resolved Public IP | Service Target |
|---|---|---|---|
| `www.corp-public.com` | `A Record` | `209.165.201.1` | `DMZ-WEB` (`172.16.50.10:80` via Static NAT) |
| `portal.corp-public.com` | `A Record` | `209.165.201.2` | `DMZ-PORTAL` (`172.16.50.20:80` via Static PAT `:8080`) |
| `www.isp-public.net` | `A Record` | `203.0.113.10` | `Public-DNS-Web` (External HTTP Outbound Test Site) |

---

## Addressing Table

| Device | Interface | IP Address | Subnet Mask | Role / Gateway |
|---|---|---|---|---|
| `ISP-R` | `Gig0/0/0` | `209.165.200.225` | `255.255.255.252` | WAN Uplink to `Edge-R1` |
| `ISP-R` | `Gig0/0/1` | `203.0.113.1` | `255.255.255.0` | Public Internet LAN Gateway (`ISP-SW`) |
| `ISP-R` | `Loopback0` | `8.8.8.8` | `255.255.255.255` | Simulated Public DNS / Reachability Target |
| `ISP-SW` | `Vlan1` (SVI) | `203.0.113.2` | `255.255.255.0` | GW: `203.0.113.1` |
| `Public-DNS-Web` | `FastEthernet0` | `203.0.113.10` | `255.255.255.0` | GW: `203.0.113.1` \| DNS: `203.0.113.10` |
| `External-User` | `FastEthernet0` | `203.0.113.100` | `255.255.255.0` | GW: `203.0.113.1` \| DNS: `203.0.113.10` |
| `Edge-R1` | `Gig0/0/0` | `209.165.200.226` | `255.255.255.252` | **NAT Outside** (WAN to `ISP-R`) + PAT Overload |
| `Edge-R1` | `Gig0/0/1` | `172.16.50.1` | `255.255.255.0` | **NAT Inside** (DMZ Gateway) |
| `Edge-R1` | `Gig0/0/2` | `10.0.0.1` | `255.255.255.252` | **NAT Inside** (`OSPF Area 0` P2P to `CORE-SW`) |
| `Edge-R1` | `Loopback0` | `1.1.1.1` | `255.255.255.255` | OSPF Router-ID (ASBR) |
| `DMZ-SW` | `Vlan50` (SVI) | `172.16.50.2` | `255.255.255.0` | GW: `172.16.50.1` (DMZ Switch Management) |
| `DMZ-WEB` | `FastEthernet0` | `172.16.50.10` | `255.255.255.0` | GW: `172.16.50.1` \| DNS: `203.0.113.10` (Static NAT `.201.1`) |
| `DMZ-PORTAL` | `FastEthernet0` | `172.16.50.20` | `255.255.255.0` | GW: `172.16.50.1` \| DNS: `203.0.113.10` (Static PAT `.201.2:8080`) |
| `CORE-SW` | `Gig0/1` (`no switchport`) | `10.0.0.2` | `255.255.255.252` | L3 Routed Uplink (`OSPF Area 0` P2P to `Edge-R1`) |
| `CORE-SW` | `Loopback0` | `2.2.2.2` | `255.255.255.255` | OSPF Router-ID |
| `CORE-SW` | `Vlan10` / `Vlan20` | `192.168.10.1` / `.20.1` | `255.255.255.0` | Staff (PAT) & VIP (Dynamic NAT) Gateways |
| `CORE-SW` | `Vlan30` / `Vlan99` | `192.168.30.1` / `.99.1` | `255.255.255.0` | IT (PAT) & Management (Internal Only) Gateways |
| `ASW-1` / `ASW-2` | `Vlan99` (SVI) | `192.168.99.11` / `.12` | `255.255.255.0` | GW: `192.168.99.1` (Floor 1 & Floor 2 Access) |
| `PC1` / `PC4` | `FastEthernet0` | `192.168.10.10` / `.11` | `255.255.255.0` | VLAN 10 (`Staff`) — GW: `.10.1` \| DNS: `203.0.113.10` |
| `PC2` / `PC5` | `FastEthernet0` | `192.168.20.10` / `.11` | `255.255.255.0` | VLAN 20 (`VIP`) — GW: `.20.1` \| DNS: `203.0.113.10` |
| `PC3` / `PC6` | `FastEthernet0` | `192.168.30.10` / `.11` | `255.255.255.0` | VLAN 30 (`IT`) — GW: `.30.1` \| DNS: `203.0.113.10` |

---

## Configuration Tasks

1. **Device Hardening:** Configured hostnames, `no ip domain-lookup`, `service password-encryption`, encrypted `enable secret`, MOTD banners, and administratively shut down all unused ports (blackholed into `VLAN 999` on enterprise switches) across all 7 network devices.
2. **Realistic ISP Edge (`ISP-R`, `ISP-SW`):** Configured `Loopback0 (8.8.8.8/32)`, Public LAN (`203.0.113.0/24`), WAN link (`209.165.200.224/30`), and a single static route for the customer public block (`209.165.201.0/29`) with **zero private routes**.
3. **3-Tier Campus Switching & OSPF (`CORE-SW`, `ASW-1`, `ASW-2`, `DMZ-SW`):**
   - Enabled `ip routing`, `spanning-tree mode rapid-pvst`, and Root Bridge priority (`24576`) on `CORE-SW`.
   - Deployed 802.1Q Trunks with `Native VLAN 999`, explicit VLAN pruning (`10,20,30,99`), and `switchport nonegotiate` between `CORE-SW` and access switches; enforced `PortFast` and `BPDU Guard` on all host and server ports.
   - Configured `OSPF Process 10` (`Area 0`, `reference-bandwidth 10000`, `passive-interface default`, `point-to-point` transit) between `CORE-SW` and `Edge-R1`, with `default-information originate` advertising `O*E2 0.0.0.0/0`.
4. **Concurrent Four-Mode NAT/PAT Engine (`Edge-R1`):**
   - Assigned `ip nat outside` on `Gig0/0/0` and `ip nat inside` on `Gig0/0/1` (DMZ) and `Gig0/0/2` (Campus).
   - Configured **Static NAT** (`172.16.50.10 ↔ 209.165.201.1`), **Static PAT** (`tcp 172.16.50.20 80 ↔ 209.165.201.2 8080`), **Dynamic NAT Pool** (`NAT_VIP_ACL → VIP_NAT_POOL 209.165.201.3–.4`), and **PAT Overload** (`NAT_PAT_ACL → Gig0/0/0 overload`).
   - Added `ip route 209.165.201.0 255.255.255.248 Null0` to blackhole unallocated public IPs and prevent WAN routing loops.
5. **Public DNS & Multi-Portal Web Services (`Public-DNS-Web`, `DMZ-WEB`, `DMZ-PORTAL`):** Deployed authoritative public DNS records on `203.0.113.10` and custom HTML pages across all three HTTP servers to visually distinguish external and DMZ services.

---

## Verification

| Test | Source | Target / Command | Verified Outcome | Result |
|---|---|---|---|---|
| Realistic ISP Routing Table | `ISP-R` | `show ip route` | Zero RFC 1918 private routes; only `S 209.165.201.0/29 via 209.165.200.226`, WAN `/30`, Public LAN `/24`, and `8.8.8.8/32` | Pass |
| Core OSPF & Pruned Trunks | `CORE-SW` | `show ip ospf neighbor`, `show ip route ospf`, `show interfaces trunk` | `FULL/-` P2P adjacency with `1.1.1.1`; learned `O*E2 0.0.0.0/0` & `O 172.16.50.0/24`; `Fa0/1–2` `802.1q`, `Native 999`, allowed `10,20,30,99` | Pass |
| Outbound PAT & Public Web | `PC1` (`VLAN 10 Staff`) | `ping 8.8.8.8`, `ping www.isp-public.net`, Browser `http://www.isp-public.net` | 0% loss (`TTL=253` / `TTL=125`), DNS resolved to `203.0.113.10`, and **Public Internet Web Portal** rendered over HTTP | Pass |
| Inbound Static NAT (1-to-1) | `External-User` (`203.0.113.100`) | `nslookup` & `ping www.corp-public.com`, Browser `http://www.corp-public.com` | Resolved to `209.165.201.1`, ICMP replies received (`TTL=126`), and **CorpNet Public Website (`DMZ-WEB`)** rendered | Pass |
| Inbound Static PAT (Port Forwarding) | `External-User` (`203.0.113.100`) | Browser `http://portal.corp-public.com:8080` | Port `209.165.201.2:8080` translated to `172.16.50.20:80` and rendered **CorpNet Partner Portal (`DMZ-PORTAL`)** | Pass |
| Live 4-Mode NAT Table & Pool Stats | `Edge-R1` | `show ip nat translations` & `show ip nat statistics` | All 4 NAT types active simultaneously (21 translations, 78 hits): Static NAT + TCP `:80`, Static PAT `:8080 → :80`, `VIP_NAT_POOL` **2/2 (100%) allocated** (`.3` & `.4`), and PAT Overload (`209.165.200.226`) across VLAN 10 & 30 | Pass |
| Management VLAN Internet Isolation | `ASW-1` (`VLAN 99`) | `ping 8.8.8.8` & `ping 192.168.99.1` | `8.8.8.8` blocked (`0/5` — excluded from NAT), while internal gateway `192.168.99.1` succeeds (`5/5`, 100%) | Pass |

### Verification Screenshots

**1. Realistic ISP Routing Table — Zero Private Routes (`ISP-R#show ip route`)**
![ISP Routing Table](screenshots/verify-isp-routing.png)

**2. Core Switch OSPF Adjacency, `O*E2` Default Route & 802.1Q Pruned Trunks (`CORE-SW`)**
![Core OSPF and Trunks](screenshots/verify-core-routing.png)

**3. Outbound PAT Reachability — Public DNS & Ping (`PC1` → `8.8.8.8` & `www.isp-public.net`)**
![Outbound PAT Ping and DNS](screenshots/verify-outbound-nat-pat.png)

**4. Outbound PAT Web Access (`PC1` → `http://www.isp-public.net`)**
![Outbound PAT Web Portal](screenshots/verify-outbound-nat-pat(2).png)

**5. Inbound Static NAT DNS Resolution & Ping (`External-User` → `www.corp-public.com`)**
![Inbound Static NAT Ping](screenshots/verify-inbound-static-nat.png)

**6. Inbound Static NAT 1-to-1 Web Access (`External-User` → `http://www.corp-public.com` / `DMZ-WEB`)**
![Inbound Static NAT Web](screenshots/verify-inbound-static-nat(2).png)

**7. Inbound Static PAT / Port Forwarding (`External-User` → `http://portal.corp-public.com:8080` / `DMZ-PORTAL`)**
![Inbound Static PAT Web](screenshots/verify-inbound-static-pat.png)

**8. Live 4-Mode NAT Translations & Pool Utilization (`Edge-R1#show ip nat translations` & `show ip nat statistics`)**
![Edge-R1 NAT Translations and Statistics](screenshots/verify-nat-translations-stats.png)

**9. Management VLAN Security Isolation (`ASW-1` Blocked from `8.8.8.8`, Internal Gateway Reachable)**
![Management VLAN Security Isolation](screenshots/verify-security-isolation.png)

---

## Project Files

| File | Description |
|---|---|
| [Project08-NAT-PAT-Internet-Connectivity.pkt](Project08-NAT-PAT-Internet-Connectivity.pkt) | Cisco Packet Tracer lab file |
| [screenshots/topology.png](screenshots/topology.png) | Logical 4-zone NAT/PAT, DMZ, and 3-tier campus topology diagram |
| [configs/ISP-R-running-config.txt](configs/ISP-R-running-config.txt) | Full running configuration of `ISP-R` (External ISP Router) |
| [configs/ISP-SW-running-config.txt](configs/ISP-SW-running-config.txt) | Full running configuration of `ISP-SW` (Public Internet Switch) |
| [configs/Edge-R1-running-config.txt](configs/Edge-R1-running-config.txt) | Full running configuration of `Edge-R1` (NAT/PAT Gateway & OSPF ASBR) |
| [configs/DMZ-SW-running-config.txt](configs/DMZ-SW-running-config.txt) | Full running configuration of `DMZ-SW` (Isolated DMZ Switch) |
| [configs/Core-SW-running-config.txt](configs/Core-SW-running-config.txt) | Full running configuration of `CORE-SW` (Layer 3 Campus Core Switch) |
| [configs/ASW-1-running-config.txt](configs/ASW-1-running-config.txt) | Full running configuration of `ASW-1` (Access Switch — Floor 1) |
| [configs/ASW-2-running-config.txt](configs/ASW-2-running-config.txt) | Full running configuration of `ASW-2` (Access Switch — Floor 2) |

---

## Skills Demonstrated

- Full-spectrum IPv4 NAT/PAT engineering: **Static NAT (1-to-1)**, **Static PAT (Port Forwarding)**, **Dynamic NAT Pool**, and **PAT / NAT Overload** operating concurrently on a single enterprise edge router
- Realistic ISP boundary simulation with zero RFC 1918 private routes and routed `/29` public IPv4 block allocation protected by a `Null0` anti-loop summary route
- Isolated DMZ design (`VLAN 50`) publishing public HTTP services via external DNS (`www.corp-public.com`, `portal.corp-public.com:8080`)
- Layer 3 Campus Core switching (`3560-24PS` SVI Inter-VLAN routing, Rapid PVST+ Root Bridge, 802.1Q pruned trunks, Native VLAN 999, PortFast, BPDU Guard) integrated with `OSPF Area 0` default route propagation (`O*E2 0.0.0.0/0`)
- Security-by-design exclusion of Management `VLAN 99` from Internet NAT translation and live verification using `show ip nat translations`, `show ip nat statistics`, `nslookup`, and multi-portal HTTP testing

> **Note:** All passwords and credentials in these configuration files are for lab/educational purposes only and are not used in production environments.
