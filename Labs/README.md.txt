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
                     FortiGate VM - port1 (WAN)
                      IP: 192.168.100.10/24
                                   │
                          Firewall, NAT & Routing
                                   │
                     FortiGate VM - port2 (LAN)
                         IP: 10.10.10.1/24
                                   │
                     VMware VMnet2 (Host-only)
             ┌─────────────────────┴─────────────────────┐
             │                                           │
      Windows Server VM                           Windows 11 Pro VM
         DC01                                      CLIENT01
      IP: 10.10.10.10                          IP: 10.10.10.20
      Roles:                                   Gateway: 10.10.10.1
      • Active Directory DS                    DNS: 10.10.10.10
      • DNS Server
      • Domain Controller
```

## IP Addressing

| Device | Interface | IP Address |
|---------|-----------|------------|
| VMware NAT Gateway | VMnet8 | 192.168.100.2 |
| FortiGate | port1 (WAN) | 192.168.100.10/24 |
| FortiGate | port2 (LAN) | 10.10.10.1/24 |
| Windows 11 VM | Ethernet | 10.10.10.20/24 |
| Windows Server VM | Ethernet | 10.10.10.10/24 | 

## Network Flow

Internet
→ VMware NAT (VMnet8)
→ FortiGate WAN (port1)
→ Firewall Policies & NAT
→ FortiGate LAN (port2)
→ VMnet2 Host-only Network
→ Windows Server VN
→ Windows 11 Client

## Features

- VMware Workstation virtual networking
- FortiGate firewall policies
- Source NAT (SNAT)
- Secure LAN segmentation
- Windows Server Domain Controller (DC01)
- Active Directory Domain Services (AD DS)
- Active Directory Users and Computers (ADUC)
- Group Policy Objects (GPO)
- Organisational Units (OUs)
- Windows 11 client joined to the Active Directory domain
- Domain user and group management
- Windows client protected behind the firewall

## Future Improvements

- Add a Kali Linux VM
- Deploy Ubuntu Server
- Configure Active Directory
- Set up DNS and DHCP
- Enable VPN on FortiGate
- Configure VLANs
