# 🏠 Homelab Network Topology

## Overview
This homelab simulates a small enterprise network using VMware Workstation and a FortiGate firewall.

- **Hypervisor:** VMware Workstation
- **Firewall:** FortiGate VM
- **WAN Network:** VMware NAT (VMnet8)
- **LAN Network:** VMware Host-only (VMnet2)
- **Client:** Windows 11 Pro

## Network Topology

```text
                     Internet
                         │
               VMware NAT (VMnet8)
            Gateway: 192.168.100.2
                         │
              FortiGate port1 (WAN)
              192.168.100.10/24
                         │
                  Firewall + NAT
                         │
              FortiGate port2 (LAN)
                10.10.10.1/24
                         │
               VMware VMnet2 (Host-only)
                         │
                Windows 11 Pro VM
                IP: 10.10.10.10
                Gateway: 10.10.10.1
```

## IP Addressing

| Device | Interface | IP Address |
|---------|-----------|------------|
| VMware NAT Gateway | VMnet8 | 192.168.100.2 |
| FortiGate | port1 (WAN) | 192.168.100.10/24 |
| FortiGate | port2 (LAN) | 10.10.10.1/24 |
| Windows 11 VM | Ethernet | 10.10.10.10/24 |

## Network Flow

Internet
→ VMware NAT (VMnet8)
→ FortiGate WAN (port1)
→ Firewall Policies & NAT
→ FortiGate LAN (port2)
→ VMnet2 Host-only Network
→ Windows 11 Client

## Features

- VMware Workstation virtual networking
- FortiGate firewall policies
- Source NAT (SNAT)
- Secure LAN segmentation
- Windows client protected behind the firewall

## Future Improvements

- Add a Kali Linux VM
- Deploy Ubuntu Server
- Configure Active Directory
- Set up DNS and DHCP
- Enable VPN on FortiGate
- Configure VLANs
