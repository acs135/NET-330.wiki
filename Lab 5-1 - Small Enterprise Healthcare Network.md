## Lab Overview

This lab involved designing and building a small enterprise network for a community healthcare facility using Packet Tracer. The network followed a simplified hierarchical model with:

- **Border/Distribution Layer** – Hospital Router (3560 Multilayer Switch)
- **Core Layer** – North-Core, South-Core, Data-Center-Core (2960 switches)
- **Edge Layer** – North Wing, South Wing, Counseling Center (2960 switches)
- **Services Layer** – DHCP and DNS servers in the Data Center

This lab integrated VLAN design, subnetting, trunking, inter-VLAN routing, DHCP, DNS, and client testing into one complete enterprise deployment.

---
# I. Network Design
## Addressing Scheme

Base network:
`10.10.0.0/16`

---
## Subnet Table

| VLAN | Name       | Network    | Mask          | Host Range              | Default Gateway | DHCP Pool Range          |
| ---- | ---------- | ---------- | ------------- | ----------------------- | --------------- | ------------------------ |
| 1    | Services   | 10.10.1.0  | 255.255.255.0 | 10.10.1.1–254           | 10.10.1.1       | 10.10.1.10-10.10.1.250   |
| 10   | Clinic     | 10.10.10.0 | 255.255.254.0 | 10.10.10.1–10.10.11.254 | 10.10.10.1      | 10.10.10.10-10.10.11.250 |
| 20   | Visitor    | 10.10.20.0 | 255.255.254.0 | 10.10.20.1–10.10.21.254 | 10.10.20.1      | 10.10.20.10-10.10.21.250 |
| 30   | Office     | 10.10.30.0 | 255.255.254.0 | 10.10.30.1–10.10.31.254 | 10.10.30.1      | 10.10.30.10-10.10.31.250 |
| 40   | Counseling | 10.10.40.0 | 255.255.254.0 | 10.10.40.1–10.10.41.254 | 10.10.40.1      | 10.10.40.10-10.10.41.250 |

Subnet sizes were selected based on host requirements:
- 300 hosts → /23
- 150 hosts → /24

---
# II. Build Phase

---
## 1. Hospital Router (3560 Multilayer Switch)

### Enable Routing
```
enable  
configure terminal  
ip routing
```

---
### Create VLANs
```
vlan 10
vlan 20  
vlan 30  
vlan 40  
```

---
### Configure VLAN Interfaces (SVIs)

```
interface vlan 1  
ip address 10.10.1.1 255.255.255.0  
no shutdown

interface vlan 10  
ip address 10.10.10.1 255.255.254.0  
no shutdown

interface vlan 20  
ip address 10.10.20.1 255.255.254.0  
no shutdown

interface vlan 30  
ip address 10.10.30.1 255.255.254.0  
no shutdown

interface vlan 40  
ip address 10.10.40.1 255.255.254.0  
no shutdown
```

> VLAN 1 required manual `no shutdown`

---
### Configure Trunk Ports to Core Switches
```
interface range FastEthernet0/1-3  
switchport trunk encapsulation dot1q  
switchport mode trunk
```

---
## 2. North-Core Switch
### Add VLANs
```
vlan 10
vlan 20  
vlan 30  
vlan 40  
```
### Configure Trunks
```
interface FastEthernet0/1  
switchport trunk encapsulation dot1q  
switchport mode trunk
```

Configuration later copied to South-Core.

---
## 3. North Wing Edge Switch
### Assign Access Ports

```
interface range FastEthernet0/2-7  
switchport mode access  
switchport access vlan 10

interface range FastEthernet0/8-11  
switchport mode access  
switchport access vlan 20

interface range FastEthernet0/12-17  
switchport mode access  
switchport access vlan 30
```
### Trunk to Core
```
interface FastEthernet0/1  
switchport trunk encapsulation dot1q  
switchport mode trunk
```

---
## 4. Data-Center-Core Switch

Only VLAN 1 required.

Connected directly to router.
No trunk required.

---
# 5. DHCP Server Configuration

### Assign Static IP
- IP: `10.10.1.2`
- Mask: `255.255.255.0`
- Gateway: `10.10.1.1`

---
### Enable DHCP Service

In Services tab:
- Turn DHCP **ON**

Created pools for:
- Clinic
- Visitor
- Office
- Counseling

Each pool included:
- Default Gateway
- Subnet Mask
- DNS Server
- Starting IP
- Maximum Users

---
### Configure DHCP Relay (On Router)

```
interface vlan 10  
ip helper-address 10.10.1.2

interface vlan 20  
ip helper-address 10.10.1.2

interface vlan 30  
ip helper-address 10.10.1.2

interface vlan 40  
ip helper-address 10.10.1.2
```

---
## DHCP Verification

Clients set to DHCP received:
- Proper IP
- Correct subnet mask
- Proper gateway
- DNS server assignment

Screenshot captured of DHCP configuration page.

---
# 6. Client Testing

- North PC successfully pinged South PC
- Cross-VLAN communication verified
- Screenshot captured

---
# 7. DNS Configuration

### Assign DNS Server Static IP
- `10.10.1.3`
### Enable DNS Service

Created A Records:
- `dns.twentyfive.com`
- `dhcp.twentyfive.com`

---
### Update DHCP Pools

Set DNS Server to:
```
10.10.1.3
```

---
## DNS Verification

From client:
```
ping dns.twentyfive.com
```

Name resolved successfully to correct IP.

Screenshot captured of DNS resolution.

---
# Key Takeaways

- Hierarchical design simplifies troubleshooting
- DHCP relay is mandatory in routed VLAN environments
- Proper subnet planning prevents scaling issues
- DNS integration completes enterprise functionality
- Incremental testing prevents major rework

---
# Deliverables Submitted

- Subnet Table
- Packet Tracer Workspace Screenshot
- DHCP assignment screenshot
- Inter-subnet ping screenshot
- DNS resolution screenshot
- Bonus configuration screenshots