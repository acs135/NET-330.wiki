## Lab Overview
This lab simulated a **small enterprise network for Foster 202 Co.** with two internal sites (Burlington - BTV and Montreal - MTL) connected via a serial link, and extended connectivity to external networks (ISPs, Partner, Customer) using **BGP**.

- VLAN design (BTV site)
- Internal enterprise networks (OSPF)
- External connectivity (BGP)
- End-to-end routing
---
# Network Summary
## Foster 202 Co. (AS 3033)
### Internal Networks

| Network Name       | Network Address   | Gateway         | Location |
|-------------------|------------------|----------------|----------|
| BTV-MTL Link      | 172.16.0.0/30    | 172.16.0.1     | WAN Link |
| BTV Core          | 172.16.10.0/24   | 172.16.10.1    | BTV      |
| BTV Dist Switch   | 172.16.5.0/24    | 172.16.5.1     | BTV VLAN |
| BTV Data Center   | 172.16.6.0/24    | 172.16.6.1     | BTV VLAN |
| Montreal LAN      | 172.16.20.0/24   | 172.16.20.1    | MTL      |

---
## VLAN Design (BTV Multilayer Switch)

| VLAN | Name        | Network        | Gateway        |
|------|------------|---------------|----------------|
| 5    | Users      | 172.16.5.0/24 | 172.16.5.1     |
| 6    | DataCenter | 172.16.6.0/24 | 172.16.6.1     |
| 10   | WAN Link   | 172.16.10.0/24| 172.16.10.1    |
### VLAN Interface Configuration (SVIs)
```
enable  
configure terminal  
ip routing

interface vlan 5  
ip address 172.16.5.1 255.255.255.0  
no shutdown

interface vlan 6  
ip address 172.16.6.1 255.255.255.0  
no shutdown
```

---
## External Networks
### Vermont ISP (AS 1010)
- 192.168.1.0/30
- 192.168.2.0/30
### Pacific ISP (AS 2054)
- 192.168.3.0/30
- 192.168.4.0/30
### Partner Network (AS 34908)
- 10.15.6.0/24
### Customer Network (AS 5132)
- 10.200.24.0/24

---
# Part 1 – Internal Routing (OSPF)
## BTV Router Configuration
### Interfaces
```
interface Serial0/0  
ip address 172.16.0.1 255.255.255.252  
no shutdown

interface FastEthernet0/0  
ip address 172.16.10.1 255.255.255.0  
no shutdown
```

---
## MTL Router Configuration

```
interface Serial0/0  
ip address 172.16.0.2 255.255.255.252  
no shutdown

interface FastEthernet0/0  
ip address 172.16.20.1 255.255.255.0  
no shutdown
```

---
## OSPF Configuration (All Internal Devices)

```
router ospf 1  
network 172.16.0.0 0.0.0.3 area 0  
network 172.16.5.0 0.0.0.255 area 0  
network 172.16.6.0 0.0.0.255 area 0  
network 172.16.10.0 0.0.0.255 area 0  
network 172.16.20.0 0.0.0.255 area 0
```

---
## OSPF Result

- All internal routes learned dynamically
- East (BTV) ↔ West (MTL) communication successful

---
# Part 2 – External Routing (BGP)
## Step 1: Default Route on BTV Router

```
ip route 0.0.0.0 0.0.0.0 192.168.2.1
```

---
## Step 2: Advertise Default into OSPF

```
router ospf 1  
default-information originate
```

---
## Step 3: Configure BGP (BTV Router)
### Create BGP Instance
```
router bgp 3033
```

---
### Define ISP Neighbors
```
neighbor 192.168.2.1 remote-as 1010  
neighbor 192.168.4.1 remote-as 2054
```

---
### Advertise Internal Networks
```
network 172.16.0.0 mask 255.255.255.252  
network 172.16.5.0 mask 255.255.255.0  
network 172.16.6.0 mask 255.255.255.0  
network 172.16.20.0 mask 255.255.255.0
```

---
### Redistribute OSPF into BGP
```
redistribute ospf 1
```

---
## Step 4: Partner & Customer Connectivity

- Partner reachable via Pacific ISP
- Customer reachable via Pacific ISP

---
# Verification
## Routing Table Check

`show ip route`

Observed:
- OSPF routes → internal networks
- BGP routes → external networks
- Default route → ISP

---
## NAT / Routing Flow (Conceptual)

- Internal VLAN traffic → BTV Router
- OSPF handles internal routing
- Default route forwards external traffic to ISP
- BGP ensures return path from external networks

---
# Key Takeaways

- VLANs segment internal enterprise networks
- OSPF provides fast and scalable internal routing
- BGP handles inter-AS communication
- Default route simplifies outbound traffic flow
- Redistribution is required between routing protocols