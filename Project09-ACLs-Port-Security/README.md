# Project 09 — Enterprise ACLs & Layer 2 Port Security (Defense-in-Depth)

![Cisco Packet Tracer](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-049FD9?style=for-the-badge&logo=cisco&logoColor=white)
![Level](https://img.shields.io/badge/Level-Advanced-EF4444?style=for-the-badge)
![Topics](https://img.shields.io/badge/Topics-Extended%20%26%20Standard%20ACLs%20%7C%20Anti--Spoofing%20%7C%20Port%20Security%20%7C%20SSHv2%20%7C%20DMZ-orange?style=for-the-badge)

## Overview

This lab implements a production-grade **Defense-in-Depth Enterprise Security Architecture (Layer 2 + Layer 3)** across an **External ISP / WAN Zone**, an **Internet Edge Perimeter Gateway (`Edge-R1`)**, an **Isolated DMZ (`VLAN 60`)**, and a **Hierarchical Internal Campus (`CORE-SW`, `ASW-1`, `ASW-2`)** with dedicated **Internal Work & Finance Servers (`VLAN 50`)**.

Built strictly according to **Cisco Enterprise Security Best Practices**, Layer 3 filtering combines **Perimeter Anti-Spoofing (`RFC 1918`)**, **DMZ Pivot Isolation**, **Inter-VLAN Extended Named ACLs placed closest to the source (`in`)**, and **Standard Named ACLs placed closest to the destination (`out` on `Vlan99` and `access-class in` on VTY lines)**. Layer 2 access hardening pairs **802.1Q pruned trunks (`Native VLAN 999`)**, **PortFast + BPDU Guard**, **blackholed unused ports**, and **all three Switch Port Security violation modes (`shutdown`, `restrict`, `protect`)** using both **Sticky** and **Static** MAC bindings—validated with a live **`Rogue-Laptop`** intrusion and `err-disabled` recovery workflow.

---

## Topology

![Network Topology](screenshots/topology.png)

**Architecture Highlights:**
- **WAN / Public Internet Zone (`ISP-R`, `ISP-SW`, `Public-Web`, `External-User`):** `ISP-R` (`ISR 4331`) maintains zero RFC 1918 private routes, hosts `Loopback0 (8.8.8.8/32)` for Internet reachability, and includes `Loopback1 (10.99.99.1/32)` to simulate spoofed RFC 1918 packets from the WAN. `Public-Web (203.0.113.10)` serves authoritative public DNS (`www.public-isp.net`, `www.corp-dmz.com`) and HTTP, while `External-User (203.0.113.100)` tests perimeter controls.
- **Perimeter Edge & NAT/PAT Gateway (`Edge-R1` — ISR 4331):** Enforces `PERIMETER_IN` on `Gig0/0/0 (in)` prior to Outside-to-Inside NAT translation (blocking RFC 1918 spoofing, Telnet/SSH, and unsolicited inbound traffic while permitting HTTP/HTTPS to `DMZ-WEB` and return session traffic), isolates the DMZ with `DMZ_IN` on `Gig0/0/1 (in)`, runs Static NAT (`172.16.60.10 ↔ 209.165.201.1`) + PAT Overload (excluding `VLAN 99`), and peers via `OSPF Area 0` with `CORE-SW`.
- **Isolated DMZ (`DMZ-SW`, `DMZ-WEB` — `VLAN 60`, `172.16.60.0/24`):** Separated public web zone protected by `DMZ_IN` (preventing lateral pivot into `192.168.0.0/16` or `10.0.0.0/8`), SSHv2 VTY restriction, and Sticky Port Security (`shutdown`).
- **Hierarchical Internal Campus (`CORE-SW`, `ASW-1`, `ASW-2`):** `CORE-SW` (`3560-24PS`) handles Inter-VLAN SVI routing (`VLANs 10, 20, 30, 40, 50, 99`), serves as the **Rapid PVST+ Root Bridge (`priority 24576`)**, hosts `APP-SRV (.50.10)` and `FIN-SRV (.50.20)`, and enforces granular Inter-VLAN Extended & Standard ACLs. `ASW-1` and `ASW-2` (`2960-24TT`) enforce pruned 802.1Q trunks, PortFast, BPDU Guard, SSHv2, and three-mode Port Security.

---

## Layer 3 ACL Security Policy Matrix

| ACL Name | Type | Device & Interface | Direction | Cisco Placement & Enforced Policy |
|---|---|---|---|---|
| `PERIMETER_IN` | Extended Named | `Edge-R1` (`Gig0/0/0`) | `in` | **Perimeter Edge (Closest to External Threat):** Drops spoofed RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), `127.0.0.0/8`, and own public block `209.165.201.0/29`; blocks inbound Telnet (`23`) & SSH (`22`); permits HTTP (`80`)/HTTPS (`443`) to `209.165.201.1` (`DMZ-WEB`) and return traffic (`established`, `udp eq domain`, `icmp echo-reply/unreachable`); explicit `deny ip any any`. |
| `DMZ_IN` | Extended Named | `Edge-R1` (`Gig0/0/1`) | `in` | **DMZ Isolation (Closest to DMZ Source):** Permits return TCP `established` and `IT-Admin` ICMP `echo-reply`; blocks `DMZ` from initiating traffic to `192.168.0.0/16` or `10.0.0.0/8`; permits outbound Internet responses. |
| `GUEST_IN` | Extended Named | `CORE-SW` (`Vlan40`) | `in` | **Closest to Source:** Permits `echo-reply` to `IT-Admin`; denies all internal RFC 1918 networks (`192.168.0.0/16`, `172.16.0.0/12`, `10.0.0.0/8`); permits Internet **DNS (`UDP 53`), HTTP (`TCP 80`), and HTTPS (`TCP 443`) only**; explicit `deny ip any any` (even blocks outbound Guest ICMP). |
| `STAFF_IN` | Extended Named | `CORE-SW` (`Vlan10`) | `in` | **Closest to Source:** Permits `APP-SRV (192.168.50.10)` and Internet; denies `FIN-SRV (192.168.50.20)`, `Finance (VLAN 20)`, `Guest (VLAN 40)`, `Mgmt (VLAN 99)`, and Staff-initiated traffic to `IT-Admin (VLAN 30)` while permitting `IT-Admin` management replies. |
| `FINANCE_IN` | Extended Named | `CORE-SW` (`Vlan20`) | `in` | **Closest to Source:** Permits `FIN-SRV (192.168.50.20)` and Internet; denies `APP-SRV (192.168.50.10)`, `Staff (VLAN 10)`, `Guest (VLAN 40)`, `Mgmt (VLAN 99)`, and Finance-initiated traffic to `IT-Admin (VLAN 30)` while permitting `IT-Admin` management replies. |
| `MGMT_OUT` | **Standard Named** | `CORE-SW` (`Vlan99`) | `out` | **Closest to Destination:** Filters by source IP at the Management VLAN boundary — permits `IT-Admin (192.168.30.0/24)` and `Mgmt (192.168.99.0/24)` only; blocks all other sources (including `VLAN 50` servers). |
| `ADMIN_VTY_ACL` | **Standard Named** | `Edge-R1`, `CORE-SW`, `ASW-1`, `ASW-2`, `DMZ-SW` | `in` (`access-class`) | **VTY Control Plane Hardening:** Restricts remote CLI access (`transport input ssh` — SSHv2 only, Telnet disabled) exclusively to `IT-Admin (192.168.30.0/24)`. |

---

## Layer 2 Port Security & Hardening Matrix

All active access ports enforce `switchport mode access`, `spanning-tree portfast`, `spanning-tree bpduguard enable`, and `switchport port-security`. All unused ports are administratively `shutdown` and parked in `VLAN 999 (Blackhole_Native)`.

| Switch | Port | Endpoint (`VLAN`) | Max MAC | MAC Learning Method | Bound MAC Address | Violation Mode |
|---|---|---|---|---|---|---|
| `ASW-1` | `Fa0/1` | `PC-Staff1` (`VLAN 10`) | `1` | Sticky MAC | `0005.5E10.4EAA` | **`shutdown`** *(err-disabled test target)* |
| `ASW-1` | `Fa0/2` | `PC-Fin1` (`VLAN 20`) | `1` | **Static MAC** | `000C.CFA3.39EB` | **`shutdown`** *(Finance static lock)* |
| `ASW-1` | `Fa0/3` | `PC-IT1` (`VLAN 30`) | `2` | Sticky MAC | `0090.0C77.7B34` | **`restrict`** *(drop + log + increment counter)* |
| `ASW-1` | `Fa0/4` | `PC-Guest1` (`VLAN 40`) | `1` | Sticky MAC | `0007.EC03.B0CA` | **`protect`** *(silent drop, counter = 0)* |
| `ASW-2` | `Fa0/1` | `PC-Staff2` (`VLAN 10`) | `1` | Sticky MAC | `0090.2144.BB69` | **`restrict`** *(drop + log + increment counter)* |
| `ASW-2` | `Fa0/2` | `PC-Fin2` (`VLAN 20`) | `1` | Sticky MAC | `0007.ECBC.380B` | **`shutdown`** *(err-disabled on violation)* |
| `ASW-2` | `Fa0/3` | `PC-Guest2` (`VLAN 40`) | `1` | Sticky MAC | `00E0.B005.C6EC` | **`protect`** *(silent drop, counter = 0)* |
| `DMZ-SW` | `Fa0/1` | `DMZ-WEB` (`VLAN 60`) | `1` | Sticky MAC | `000A.F3D3.0C10` | **`shutdown`** *(DMZ server MAC lock)* |

---

## Addressing Table

| Device | Interface | IP Address | Subnet Mask | Role / Gateway / DNS |
|---|---|---|---|---|
| `ISP-R` | `Gig0/0/0` / `Gig0/0/1` | `209.165.200.225/30` / `203.0.113.1/24` | `.252` / `.0` | WAN Uplink to `Edge-R1` & Public LAN GW |
| `ISP-R` | `Lo0` / `Lo1` | `8.8.8.8/32` / `10.99.99.1/32` | `.255` | Public Internet Target & RFC 1918 Spoof Source |
| `ISP-SW` | `Vlan1` | `203.0.113.2` | `255.255.255.0` | GW: `203.0.113.1` |
| `Public-Web` | `FastEthernet0` | `203.0.113.10` | `255.255.255.0` | GW: `203.0.113.1` \| Authoritative DNS + HTTP |
| `External-User` | `FastEthernet0` | `203.0.113.100` | `255.255.255.0` | GW: `203.0.113.1` \| DNS: `203.0.113.10` |
| `Edge-R1` | `Gig0/0/0` | `209.165.200.226` | `255.255.255.252` | **NAT Outside** + `PERIMETER_IN (in)` + PAT |
| `Edge-R1` | `Gig0/0/1` | `172.16.60.1` | `255.255.255.0` | **NAT Inside** (DMZ GW) + `DMZ_IN (in)` |
| `Edge-R1` | `Gig0/0/2` / `Lo0` | `10.0.0.1/30` / `1.1.1.1/32` | `.252` / `.255` | **NAT Inside** (`OSPF Area 0` P2P) & Router-ID |
| `DMZ-SW` | `Vlan60` | `172.16.60.2` | `255.255.255.0` | GW: `172.16.60.1` (SSHv2 `ADMIN_VTY_ACL`) |
| `DMZ-WEB` | `FastEthernet0` | `172.16.60.10` | `255.255.255.0` | GW: `172.16.60.1` \| Static NAT → `209.165.201.1` |
| `CORE-SW` | `Gig0/1` / `Lo0` | `10.0.0.2/30` / `2.2.2.2/32` | `.252` / `.255` | Routed L3 Uplink (`OSPF Area 0`) & Router-ID |
| `CORE-SW` | `Vlan10` / `Vlan20` | `192.168.10.1` / `192.168.20.1` | `255.255.255.0` | Staff (`STAFF_IN`) & Finance (`FINANCE_IN`) GWs |
| `CORE-SW` | `Vlan30` / `Vlan40` | `192.168.30.1` / `192.168.40.1` | `255.255.255.0` | IT-Admin (Full Access) & Guest (`GUEST_IN`) GWs |
| `CORE-SW` | `Vlan50` / `Vlan99` | `192.168.50.1` / `192.168.99.1` | `255.255.255.0` | Internal-Servers & Mgmt (`MGMT_OUT out`) GWs |
| `ASW-1` / `ASW-2` | `Vlan99` | `192.168.99.11` / `.12` | `255.255.255.0` | GW: `192.168.99.1` (SSHv2 `ADMIN_VTY_ACL`) |
| `APP-SRV` / `FIN-SRV` | `FastEthernet0` | `192.168.50.10` / `.20` | `255.255.255.0` | VLAN 50 — GW: `.50.1` \| Work & Finance Servers |
| `PC-Staff1` / `2` | `FastEthernet0` | `192.168.10.10` / `.11` | `255.255.255.0` | VLAN 10 (`Staff`) — GW: `.10.1` \| DNS: `203.0.113.10` |
| `PC-Fin1` / `2` | `FastEthernet0` | `192.168.20.10` / `.11` | `255.255.255.0` | VLAN 20 (`Finance`) — GW: `.20.1` \| DNS: `203.0.113.10` |
| `PC-IT1` | `FastEthernet0` | `192.168.30.10` | `255.255.255.0` | VLAN 30 (`IT-Admin`) — GW: `.30.1` \| DNS: `203.0.113.10` |
| `PC-Guest1` / `2` | `FastEthernet0` | `192.168.40.10` / `.11` | `255.255.255.0` | VLAN 40 (`Guest`) — GW: `.40.1` \| DNS: `203.0.113.10` |

---

## Configuration Tasks

1. **Perimeter Defense, Anti-Spoofing & NAT/PAT (`Edge-R1`, `ISP-R`, `ISP-SW`):**
   - Configured `ISP-R` with zero RFC 1918 routes, `Loopback0 (8.8.8.8/32)`, `Loopback1 (10.99.99.1/32)` for spoof testing, and a single static route for the customer public block (`209.165.201.0/29`).
   - Deployed `PERIMETER_IN` on `Edge-R1 Gig0/0/0 in` and `DMZ_IN` on `Gig0/0/1 in`, paired with Static NAT (`DMZ-WEB ↔ 209.165.201.1`), PAT Overload (`NAT_OUTBOUND_ACL`, excluding `VLAN 99`), `Null0` anti-loop summary route, and `OSPF Area 0` default route origination.
2. **Inter-VLAN Segmentation & Cisco Best-Practice ACLs (`CORE-SW`):**
   - Configured `ip routing`, Rapid PVST+ Root (`priority 24576`), 802.1Q pruned trunks (`Native VLAN 999`, `switchport nonegotiate`), six SVIs (`VLANs 10, 20, 30, 40, 50, 99`), and `OSPF Area 0`.
   - Applied Extended Named ACLs **`GUEST_IN`**, **`STAFF_IN`**, and **`FINANCE_IN`** inbound on source SVIs, and Standard Named ACL **`MGMT_OUT`** outbound on `Vlan99`.
3. **Control-Plane SSHv2 Hardening (All 5 Enterprise Devices):**
   - Generated 1024-bit RSA keys (`ip domain-name corp.local`), enforced `ip ssh version 2`, disabled Telnet (`transport input ssh`), applied `access-class ADMIN_VTY_ACL in` on VTY lines, and encrypted local credentials (`enable secret`, `service password-encryption`).
4. **Layer 2 Port Security & Access Hardening (`ASW-1`, `ASW-2`, `DMZ-SW`):**
   - Enabled `spanning-tree portfast` and `spanning-tree bpduguard enable` on all endpoint ports, blackholed and shut down all unused ports in `VLAN 999`, and deployed Sticky & Static Port Security across `shutdown`, `restrict`, and `protect` violation modes.

---

## Verification

| Test | Source | Target / Command | Verified Outcome | Result |
|---|---|---|---|---|
| Perimeter Inbound HTTP (Allowed) | `External-User` | Browser `http://www.corp-dmz.com` | Resolved to `209.165.201.1`, permitted by `PERIMETER_IN`, translated to `172.16.60.10`, and rendered **CorpNet Public DMZ Website** | Pass |
| Perimeter Inbound Telnet (Blocked) | `External-User` | `telnet 209.165.200.226` & `telnet 209.165.201.1` | Both dropped (`% Connection timed out; remote host not responding`) | Pass |
| Anti-Spoofing & Edge ACL Counters | `ISP-R` (`Lo1 10.99.99.1`) & `Edge-R1` | Extended Ping + `Edge-R1#show access-lists` | `PERIMETER_IN` counters: `deny ip 10.0.0.0/8` (**5 matches**), `deny tcp eq telnet` (**24 matches**), `permit eq www` (**5 matches**); `DMZ_IN` counters active | Pass |
| Guest VLAN 40 Isolation | `PC-Guest1` | Browser `http://www.public-isp.net` + Ping internal & `8.8.8.8` | Public Web Portal rendered over DNS + HTTP; pings to `192.168.10.10`, `.50.10`, `.99.11`, and `8.8.8.8` all blocked (`Destination host unreachable`) | Pass |
| Staff VLAN 10 Segmentation | `PC-Staff1` | `ping 192.168.50.10`, `8.8.8.8`, `192.168.50.20` | `APP-SRV` (`TTL=127`) & `8.8.8.8` (`TTL=253`) 0% loss; `FIN-SRV (.50.20)` blocked (`Destination host unreachable`, 100% loss) | Pass |
| Finance VLAN 20 Segmentation | `PC-Fin1` | `ping 192.168.50.20`, `8.8.8.8`, `192.168.50.10` | `FIN-SRV` (`TTL=127`) & `8.8.8.8` (`TTL=253`) 0% loss; `APP-SRV (.50.10)` blocked (`Destination host unreachable`, 100% loss) | Pass |
| Core ACL Live Hit Counters | `CORE-SW` | `show access-lists` | Verified exact matches across `GUEST_IN` (12 internal denies, 3 DNS, 7 HTTP, 4 ICMP denies), `STAFF_IN` (9 permits / 4 denies), `FINANCE_IN` (4 permits / 4 denies), and Standard ACL `MGMT_OUT` (**4 denies**) | Pass |
| SSHv2 VTY Access Control (`ADMIN_VTY_ACL`) | `PC-IT1` vs `PC-Staff1` | `ssh -l netadmin` & `telnet` to `ASW-1`, `CORE-SW`, `Edge-R1` | `PC-IT1` authenticated via SSHv2 to `ASW-1#` & `Edge-R1#` (Telnet closed); `PC-Staff1` SSH to `192.168.10.1` & `10.0.0.1` refused (`% Connection refused by remote host`) | Pass |
| Port Security `shutdown` Intrusion Test | `Rogue-Laptop` (`00E0.A317.AD91`) on `ASW-1 Fa0/1` | `show port-security`, `show port-security interface fa0/1`, `show interfaces status` | Port immediately transitioned to **`Secure-shutdown` (`err-disabled`)**, recorded offending MAC `00E0.A317.AD91:10`, and incremented `Security Violation Count : 1` | Pass |
| Port Recovery & Sticky/Static MAC Table | `ASW-1` (`PC-Staff1` reconnected) | `shutdown` / `no shutdown`, `show port-security address` | `Fa0/1` restored to `up/up` (violations reset to `0`); table verified both `SecureSticky` (`Fa0/1, 3, 4`) and `SecureConfigured` (`000C.CFA3.39EB` on `Fa0/2`) | Pass |

### Verification Screenshots

**1. Perimeter Inbound HTTP Permitted (`External-User` → `http://www.corp-dmz.com` / `DMZ-WEB`)**
![Perimeter Inbound HTTP Permitted](screenshots/verify-perimeter-external.png)

**2. Perimeter Inbound Telnet Blocked (`External-User` → `209.165.200.226` & `209.165.201.1`)**
![Perimeter Inbound Telnet Blocked](screenshots/verify-perimeter-external(2).png)

**3. Edge Perimeter Anti-Spoofing & DMZ ACL Hit Counters (`Edge-R1#show access-lists`)**
![Edge-R1 ACL Hit Counters](screenshots/verify-edge-acls-counters.png)

**4. Guest VLAN 40 Allowed Internet Web (`PC-Guest1` → `http://www.public-isp.net` via DNS + HTTP)**
![Guest VLAN Allowed Web Access](screenshots/verify-guest-acl.png)

**5. Guest VLAN 40 Blocked from Internal VLANs, Servers, Mgmt & ICMP (`PC-Guest1`)**
![Guest VLAN Internal and ICMP Blocked](screenshots/verify-guest-acl(2).png)

**6. Staff VLAN 10 Micro-Segmentation (`APP-SRV` & `8.8.8.8` Allowed; `FIN-SRV` Blocked)**
![Staff VLAN ACL Verification](screenshots/verify-staff-acl.png)

**7. Finance VLAN 20 Micro-Segmentation (`FIN-SRV` & `8.8.8.8` Allowed; `APP-SRV` Blocked)**
![Finance VLAN ACL Verification](screenshots/verify-finance-acl.png)

**8. Core Switch Extended & Standard ACL Live Hit Counters (`CORE-SW#show access-lists`)**
![CORE-SW ACL Hit Counters](screenshots/verify-core-acls-counters.png)

**9. SSHv2 VTY Protection (`PC-IT1` SSH Allowed / Telnet Refused vs `PC-Staff1` SSH Refused)**
![SSHv2 VTY ACL Verification](screenshots/verify-ssh-vty-acl.png)

**10. Layer 2 Port Security `shutdown` Violation (`Rogue-Laptop` Triggers `err-disabled` on `ASW-1 Fa0/1`)**
![Port Security Shutdown Violation](screenshots/verify-portsec-shutdown.png)

**11. Port Recovery & Sticky/Static Secure MAC Table (`ASW-1#show port-security address`)**
![Port Security Recovery and MAC Table](screenshots/verify-portsec-recovery.png)

---

## Project Files

| File | Description |
|---|---|
| [Project09-ACLs-Port-Security.pkt](Project09-ACLs-Port-Security.pkt) | Cisco Packet Tracer lab file |
| [screenshots/topology.png](screenshots/topology.png) | Logical Defense-in-Depth WAN, DMZ, Core, and Access topology diagram |
| [configs/ISP-R-running-config.txt](configs/ISP-R-running-config.txt) | Full running configuration of `ISP-R` (External ISP Router & Spoof Test Source) |
| [configs/ISP-SW-running-config.txt](configs/ISP-SW-running-config.txt) | Full running configuration of `ISP-SW` (Public Internet Switch) |
| [configs/Edge-R1-running-config.txt](configs/Edge-R1-running-config.txt) | Full running configuration of `Edge-R1` (Perimeter ACLs, DMZ Isolation, NAT/PAT, OSPF, SSHv2) |
| [configs/DMZ-SW-running-config.txt](configs/DMZ-SW-running-config.txt) | Full running configuration of `DMZ-SW` (Isolated DMZ Switch with SSHv2 & Port Security) |
| [configs/Core-SW-running-config.txt](configs/Core-SW-running-config.txt) | Full running configuration of `CORE-SW` (L3 Core, Inter-VLAN Extended/Standard ACLs, OSPF, SSHv2) |
| [configs/ASW-1-running-config.txt](configs/ASW-1-running-config.txt) | Full running configuration of `ASW-1` (Floor 1 Access — Shutdown Sticky/Static, Restrict, Protect) |
| [configs/ASW-2-running-config.txt](configs/ASW-2-running-config.txt) | Full running configuration of `ASW-2` (Floor 2 Access — Restrict, Shutdown Sticky, Protect) |

---

## Skills Demonstrated

- **Defense-in-Depth Enterprise Security (Layer 2 + Layer 3):** Layered perimeter anti-spoofing, DMZ lateral-movement prevention, Inter-VLAN micro-segmentation, control-plane SSHv2 hardening, and switchport MAC enforcement
- **Cisco ACL Placement Best Practices:** Deploying **Extended Named ACLs** closest to the source (`PERIMETER_IN`, `DMZ_IN`, `GUEST_IN`, `STAFF_IN`, `FINANCE_IN`) with stateful return-traffic handling (`established`, `echo-reply`, `udp eq domain`), and **Standard Named ACLs** closest to the destination (`MGMT_OUT` on `Vlan99 out`, `ADMIN_VTY_ACL` on VTY `in`)
- **NAT & Perimeter Order of Operations:** Matching pre-NAT Inside Global addresses (`209.165.201.1`) on inbound WAN ACLs while excluding Management `VLAN 99` from outbound PAT translation
- **Layer 2 Switch Hardening & Port Security:** Configuring Sticky and Static MAC bindings across all three violation modes (`shutdown`, `restrict`, `protect`), 802.1Q pruned trunks with `Native/Blackhole VLAN 999`, `PortFast`, `BPDU Guard`, and recovering `err-disabled` ports after a simulated rogue-device attack
- **Live Security Auditing & Verification:** Validating positive and negative security policies using `show access-lists` hit counters, `show port-security`, `show port-security interface`, `show port-security address`, `show interfaces status`, SSHv2/Telnet tests, and browser/ICMP probes

> **Note:** All passwords and credentials in these configuration files are for lab/educational purposes only and are not used in production environments.
