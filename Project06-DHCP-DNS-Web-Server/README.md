# Project 06 — Enterprise DHCP Relay, DNS & Web Server (Hierarchical Campus)

![Cisco Packet Tracer](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-049FD9?style=for-the-badge&logo=cisco&logoColor=white)
![Level](https://img.shields.io/badge/Level-Intermediate-F59E0B?style=for-the-badge)
![Topics](https://img.shields.io/badge/Topics-DHCP%20Relay%20%7C%20DNS%20%7C%20HTTP%20%7C%20Campus%20Design-orange?style=for-the-badge)

## Overview

This lab implements a **3-tier Cisco Hierarchical Campus Network** with an **isolated Server Farm block** delivering core enterprise infrastructure services — centralized **DHCP**, internal **DNS (`corp.local`)**, and a corporate **HTTP/HTTPS Web Portal** — across a Cisco ISR 4331 core router (`R1`), four Catalyst 2960-24TT switches (`DSW1`, `ASW1`, `ASW2`, `SRV-SW`), three dedicated servers (`DHCP-SRV`, `DNS-SRV`, `WEB-SRV`), and six department workstations (`PC1`–`PC6`).

User VLANs (`Sales`, `HR`, `IT`) are strictly segmented at Layer 2 from the Server Farm (`VLAN 50`) using **explicit 802.1Q trunk VLAN pruning** on `DSW1`, forcing all client-to-server traffic through Layer 3 Inter-VLAN routing on `R1`. Workstations across all access VLANs obtain IPv4 configurations automatically via **DHCP Relay Agent (`ip helper-address`)**, resolve internal FQDNs (`www.corp.local`, `portal.corp.local`) through `DNS-SRV`, and access the custom **CorpNet Enterprise Portal** hosted on `WEB-SRV`.

---

## Topology

![Network Topology](screenshots/topology.png)

**Design Highlights:**
- **Core / Edge Routing Layer (`R1` — ISR 4331):** Performs Router-on-a-Stick Inter-VLAN routing across 5 routed VLANs (`10, 20, 30, 50, 99`) plus untagged Native `VLAN 999`, and acts as the **DHCP Relay Agent (`ip helper-address 192.168.50.10`)** for all client VLANs.
- **Distribution Layer (`DSW1` — Catalyst 2960-24TT):** Acts as the **Rapid PVST+ Root Bridge** (`priority 24576`) and enforces **Layer 2 isolation via trunk pruning** — forwarding only `10,20,30,99` to access switches (`ASW1`, `ASW2`) and only `50,99` over a dedicated 1 Gbps trunk (`Gig0/2`) to the Server Farm (`SRV-SW`).
- **Access Layer (`ASW1`, `ASW2`):** Floor switches serving `Sales (VLAN 10)`, `HR (VLAN 20)`, and `IT (VLAN 30)` with **PortFast** and **BPDU Guard** enabled on all host ports.
- **Isolated Server Farm Block (`SRV-SW` — VLAN 50):** Dedicated switch hosting `DHCP-SRV`, `DNS-SRV`, and `WEB-SRV` in `192.168.50.0/24`, completely isolated from user broadcast domains.

---

## VLAN & DHCP Pool Plan

| VLAN ID | Name | Network | Gateway (`R1`) | Excluded / Reserved | Dynamic DHCP Pool (`DHCP-SRV`) |
|---|---|---|---|---|---|
| 10 | `Sales` | `192.168.10.0/24` | `192.168.10.1` | `.1 – .20` | `VLAN10_Sales`: `.21 – .220` (DNS: `192.168.50.20`) |
| 20 | `HR` | `192.168.20.0/24` | `192.168.20.1` | `.1 – .20` | `VLAN20_HR`: `.21 – .220` (DNS: `192.168.50.20`) |
| 30 | `IT` | `192.168.30.0/24` | `192.168.30.1` | `.1 – .20` | `VLAN30_IT`: `.21 – .220` (DNS: `192.168.50.20`) |
| 50 | `Servers` | `192.168.50.0/24` | `192.168.50.1` | `.1 – .99` (Static Servers) | `serverPool`: `.100 – .149` |
| 99 | `Management` | `192.168.99.0/24` | `192.168.99.1` | All Static | Switch Management SVIs only |
| 999 | `Native_Unused` | — | — | — | Trunk Native VLAN & Unused Port Blackhole |

---

## DNS & Web Service Plan (`corp.local`)

| FQDN / Record | Record Type | Target / IP Address | Service Role |
|---|---|---|---|
| `www.corp.local` | `A Record` | `192.168.50.30` | CorpNet Enterprise Web Portal (`HTTP/HTTPS`) |
| `portal.corp.local` | `CNAME` | `www.corp.local` | Portal Alias pointing to Web Server |
| `dhcp.corp.local` | `A Record` | `192.168.50.10` | Central Multi-VLAN DHCP Server |
| `dns.corp.local` | `A Record` | `192.168.50.20` | Internal Authoritative DNS Server |
| `r1.corp.local` | `A Record` | `192.168.99.1` | Core Router Management Interface |

---

## Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway / Role |
|---|---|---|---|---|
| `R1` | `Gig0/0/0.10` | `192.168.10.1` | `255.255.255.0` | VLAN 10 Gateway + DHCP Relay (`192.168.50.10`) |
| `R1` | `Gig0/0/0.20` | `192.168.20.1` | `255.255.255.0` | VLAN 20 Gateway + DHCP Relay (`192.168.50.10`) |
| `R1` | `Gig0/0/0.30` | `192.168.30.1` | `255.255.255.0` | VLAN 30 Gateway + DHCP Relay (`192.168.50.10`) |
| `R1` | `Gig0/0/0.50` | `192.168.50.1` | `255.255.255.0` | VLAN 50 Server Farm Gateway |
| `R1` | `Gig0/0/0.99` | `192.168.99.1` | `255.255.255.0` | VLAN 99 Management Gateway |
| `R1` | `Gig0/0/0.999` | *Unassigned* | — | Native VLAN 999 (Untagged Blackhole) |
| `DSW1` | `VLAN 99` (SVI) | `192.168.99.10` | `255.255.255.0` | GW: `192.168.99.1` (Distribution Root Bridge) |
| `ASW1` | `VLAN 99` (SVI) | `192.168.99.11` | `255.255.255.0` | GW: `192.168.99.1` (Access Switch — Floor 1) |
| `ASW2` | `VLAN 99` (SVI) | `192.168.99.12` | `255.255.255.0` | GW: `192.168.99.1` (Access Switch — Floor 2) |
| `SRV-SW` | `VLAN 99` (SVI) | `192.168.99.50` | `255.255.255.0` | GW: `192.168.99.1` (Server Farm Switch) |
| `DHCP-SRV` | `FastEthernet0` | `192.168.50.10` | `255.255.255.0` | GW: `192.168.50.1` \| DNS: `192.168.50.20` (`SRV-SW Fa0/1`) |
| `DNS-SRV` | `FastEthernet0` | `192.168.50.20` | `255.255.255.0` | GW: `192.168.50.1` \| DNS: `192.168.50.20` (`SRV-SW Fa0/2`) |
| `WEB-SRV` | `FastEthernet0` | `192.168.50.30` | `255.255.255.0` | GW: `192.168.50.1` \| DNS: `192.168.50.20` (`SRV-SW Fa0/3`) |
| `PC1`, `PC4` | `FastEthernet0` | `DHCP` (`192.168.10.21+`) | `255.255.255.0` | VLAN 10 (Sales) — `ASW1/ASW2 Fa0/1` |
| `PC2`, `PC5` | `FastEthernet0` | `DHCP` (`192.168.20.21+`) | `255.255.255.0` | VLAN 20 (HR) — `ASW1/ASW2 Fa0/2` |
| `PC3`, `PC6` | `FastEthernet0` | `DHCP` (`192.168.30.21+`) | `255.255.255.0` | VLAN 30 (IT) — `ASW1/ASW2 Fa0/3` |

---

## Configuration Tasks

1. **Device Hardening:** Configured hostnames, `no ip domain-lookup`, `service password-encryption`, encrypted `enable secret`, and MOTD banners on `R1`, `DSW1`, `ASW1`, `ASW2`, and `SRV-SW`.
2. **Inter-VLAN Routing & DHCP Relay (`R1`):** Configured 802.1Q subinterfaces (`Gig0/0/0.10`, `.20`, `.30`, `.50`, `.99`, and native `.999`), enabled `ip helper-address 192.168.50.10` on all client VLAN gateways to forward DHCP broadcasts as unicast to `DHCP-SRV`, and shut down unused router ports (`Gig0/0/1–2`).
3. **Hierarchical Switching & VLAN Pruning (`DSW1`, `ASW1`, `ASW2`, `SRV-SW`):**
   - Enabled `spanning-tree mode rapid-pvst` globally and configured `DSW1` as the primary Root Bridge (`priority 24576`) for all active VLANs.
   - Enforced `Native VLAN 999`, `switchport nonegotiate`, and strict trunk pruning (`10,20,30,99` toward Access switches; `50,99` toward `SRV-SW`; `10,20,30,50,99` toward `R1`).
   - Hardened all host and server ports with `spanning-tree portfast` and `spanning-tree bpduguard enable`; shut down all unused switchports and assigned them to blackhole `VLAN 999`.
   - Configured Management SVIs (`VLAN 99`) and `ip default-gateway 192.168.99.1` on all four switches.
4. **Centralized DHCP Services (`DHCP-SRV`):** Configured static IP `192.168.50.10`, excluded `.1–.20` on client scopes (`.1–.99` on `serverPool`) via start-IP boundaries, and created dedicated pools (`VLAN10_Sales`, `VLAN20_HR`, `VLAN30_IT`) distributing gateway and internal DNS (`192.168.50.20`).
5. **Internal DNS & Corporate Web Portal (`DNS-SRV`, `WEB-SRV`):** Configured `corp.local` A and CNAME records on `DNS-SRV` (`192.168.50.20`), and deployed a custom HTML corporate portal (`index.html`) on `WEB-SRV` (`192.168.50.30`) with HTTP/HTTPS enabled.

---

## Verification

| Test | Source | Target / Command | Purpose | Result |
|---|---|---|---|---|
| Inter-VLAN Interfaces & Routing | `R1` | `show ip interface brief` & `show ip route` | Verify all 6 subinterfaces (`up/up`) and 5 directly connected routed subnets | Pass |
| Trunk Hardening & VLAN Pruning | `DSW1` | `show interfaces trunk` | Verify `Native 999`, `50,99` isolated to `Gig0/2` (`SRV-SW`), and `10,20,30,99` on Access trunks | Pass |
| Cross-VLAN DHCP Relay Lease | Client PC (`VLAN 10`) | `ipconfig /all` | Verify lease `192.168.10.22` (respecting `.1–.20` exclusion), GW `.10.1`, DHCP `.50.10`, DNS `.50.20` | Pass |
| DNS A & CNAME Resolution | Client PC | `nslookup www.corp.local` & `nslookup portal.corp.local` | Verify `DNS-SRV (192.168.50.20)` resolves both A record and CNAME alias to `192.168.50.30` | Pass |
| FQDN Reachability | Client PC | `ping www.corp.local` | Verify end-to-end routed ICMP reachability (`TTL=127`, 1 hop via `R1`) | Pass |
| Corporate Web Portal | Client PC Web Browser | `http://www.corp.local` | Verify custom **CorpNet Enterprise Portal** HTML page renders over HTTP via DNS | Pass |

### Verification Screenshots

**1. Core Router Subinterfaces & Routing Table (`R1#show ip interface brief` & `show ip route`)**
![R1 Inter-VLAN Routing](screenshots/verify-r1-routing.png)

**2. Distribution Switch Trunk Pruning & Server Farm Isolation (`DSW1#show interfaces trunk`)**
![DSW1 Trunk Pruning](screenshots/verify-dsw1-trunks.png)

**3. Cross-VLAN DHCP Relay Lease Verification (`ipconfig /all`)**
![DHCP Lease Verification](screenshots/verify-dhcp-leases.png)

**4. Internal DNS Resolution (`nslookup` A/CNAME) & FQDN Ping (`www.corp.local`)**
![DNS and Ping Verification](screenshots/verify-dns-nslookup.png)

**5. Corporate Web Portal Access via FQDN (`http://www.corp.local`)**
![Web Portal Verification](screenshots/verify-web-browser.png)

---

## Project Files

| File | Description |
|---|---|
| [Project06-DHCP-DNS-Web-Server.pkt](Project06-DHCP-DNS-Web-Server.pkt) | Cisco Packet Tracer lab file |
| [screenshots/topology.png](screenshots/topology.png) | Hierarchical campus topology diagram |
| [configs/R1-running-config.txt](configs/R1-running-config.txt) | Full running configuration of `R1` (Core Router / DHCP Relay) |
| [configs/DSW1-running-config.txt](configs/DSW1-running-config.txt) | Full running configuration of `DSW1` (Distribution Switch) |
| [configs/ASW1-running-config.txt](configs/ASW1-running-config.txt) | Full running configuration of `ASW1` (Access Switch — Floor 1) |
| [configs/ASW2-running-config.txt](configs/ASW2-running-config.txt) | Full running configuration of `ASW2` (Access Switch — Floor 2) |
| [configs/SRV-SW-running-config.txt](configs/SRV-SW-running-config.txt) | Full running configuration of `SRV-SW` (Server Farm Switch) |

---

## Skills Demonstrated

- 3-tier Cisco Hierarchical Campus design with an isolated Server Farm block (`VLAN 50`)
- Router-on-a-Stick Inter-VLAN routing (`ISR 4331`) and cross-VLAN **DHCP Relay Agent (`ip helper-address`)**
- Centralized multi-VLAN DHCP scope design with gateway and static-server address exclusions
- Internal DNS administration (`A` and `CNAME` records under `corp.local`) and HTTP/HTTPS Web Server deployment
- Layer 2 broadcast isolation via 802.1Q trunk VLAN pruning, Native VLAN 999, DTP suppression, Rapid PVST+, PortFast, BPDU Guard, and unused-port blackholing
- End-to-end service validation using `ipconfig /all`, `nslookup`, `ping`, Web Browser, and IOS `show` commands

> **Note:** All passwords and credentials in these configuration files are for lab/educational purposes only and are not used in production environments.
