# Project 01 – Basic Device Configuration & SSH

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-green)

##  Overview
Initial secure configuration of a Cisco router and switch in a small LAN,
including hostname, passwords, banners, management IP, and secure remote
access using **SSH v2**.


##  Addressing Table
| Device | Interface | IP Address    | Subnet Mask   | Default Gateway |
|--------|-----------|---------------|---------------|-----------------|
| R1     | G0/0/0    | 192.168.10.1  | 255.255.255.0 | N/A             |
| S1     | VLAN 1    | 192.168.10.2  | 255.255.255.0 | 192.168.10.1    |
| PC1    | NIC       | 192.168.10.10 | 255.255.255.0 | 192.168.10.1    |
| PC2    | NIC       | 192.168.10.11 | 255.255.255.0 | 192.168.10.1    |

##  Configuration Tasks
- Set hostnames and disabled DNS lookup
- Secured privileged EXEC mode with `enable secret`
- Secured console access with a password
- Encrypted plain-text passwords (`service password-encryption`)
- Configured a MOTD banner
- Assigned interface IP and switch management SVI (VLAN 1)
- Configured local user, RSA keys (1024-bit), and **SSH version 2**
- Restricted VTY lines to SSH only (`transport input ssh`)

##  Verification
| Test | Result |
|------|--------|
| PC1 → PC2 ping |  Success |
| PC1 → R1 / S1 ping |  Success |
| SSH from PC1 to R1 |  Success |

![Verification](Project01-Basic-Device-Config/1.png)



![Verification](Project01-Basic-Device-Config/2.png)

**Useful commands:** `show ip interface brief`, `show running-config`, `show ip ssh`

##  Files
| File | Description |
|------|-------------|
| [`ssh.pkt`](ssh.pkt) | Packet Tracer lab file |
| [`configuration.txt`](configuration.txt) | Device running configurations |
| `1.png` / `2.png` |  verification screenshots |

##  Skills Demonstrated
Cisco IOS CLI · Device Hardening · SSH · IP Addressing · Troubleshooting

>  Passwords in this lab are for educational purposes only.
