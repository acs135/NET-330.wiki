## Lab Overview
This lab focused on configuring **OSPF (Open Shortest Path First)** in a multi-router enterprise network using Packet Tracer. The goal was to dynamically route traffic between four routers and allow communication between two end devices (East PC and West PC).

Unlike previous labs that used static routing, this lab introduced **dynamic routing**, where routers automatically share network information and build routing tables.

---
## Network Design Summary

Base network:

`10.X.0.0`

Where **X = birthdate number**
### Subnets Used

| Network Name                  | Network Address | Mask              | Gateway        | Router |
|------------------------------|----------------|------------------|---------------|--------|
| Border ↔ Data Center         | 10.X.1.0       | 255.255.255.248  | 10.X.1.1      | Border |
| East ↔ Data Center           | 10.X.1.20      | 255.255.255.252  | 10.X.1.21     | East   |
| Data Center ↔ West           | 10.X.1.32      | 255.255.255.252  | 10.X.1.33     | DC     |
| East LAN                     | 10.X.20.0      | 255.255.255.0    | 10.X.20.1     | East   |
| West LAN                     | 10.X.40.0      | 255.255.255.0    | 10.X.40.1     | West   |

---
## Step 1: Router Interface Configuration

Each router interface was assigned an IP based on the subnet table.
### Example – East Router
```
enable  
configure terminal

interface FastEthernet0/0  
ip address 10.X.20.1 255.255.255.0  
no shutdown

interface FastEthernet0/1  
ip address 10.X.1.22 255.255.255.252  
no shutdown
```

---
### Example – West Router
```
interface FastEthernet0/0  
ip address 10.X.40.1 255.255.255.0  
no shutdown

interface FastEthernet0/1 
ip address 10.X.1.34 255.255.255.252  
no shutdown
```

---
### Important Note
- /30 networks only allow **2 usable IPs**
- The “gateway router” uses the **first usable IP**
- The second router uses the **only remaining IP**

---
## Step 2: Configure Hostnames

Each router was renamed to include my name.

Example:
```
hostname Aidan-EastRouter  
hostname Aidan-WestRouter  
hostname Aidan-DataCenter  
hostname Aidan-Border
```

This ensured the lab file could be identified as my work.

---
## Step 3: Configure End Devices
### East PC
- IP: `10.X.20.10`
- Mask: `255.255.255.0`
- Gateway: `10.X.20.1`
### West PC
- IP: `10.X.40.10`
- Mask: `255.255.255.0`
- Gateway: `10.X.40.1`

---
## Step 4: Configure OSPF on All Routers

OSPF was configured on each router to advertise all directly connected networks into **Area 0**.

---
### Basic OSPF Configuration

```
router ospf 1  
network 10.X.0.0 0.0.255.255 area 0
```

OR more specifically per network:

---
### Example – East Router
```
router ospf 1  
network 10.X.20.0 0.0.0.255 area 0  
network 10.X.1.20 0.0.0.3 area 0
```

---
### Example – West Router
```
router ospf 1  
network 10.X.40.0 0.0.0.255 area 0  
network 10.X.1.32 0.0.0.3 area 0
```

---
### Example – Data Center Router
```
router ospf 1  
network 10.X.1.20 0.0.0.3 area 0  
network 10.X.1.32 0.0.0.3 area 0  
network 10.X.1.0 0.0.0.7 area 0
```

---
### Example – Border Router
```
router ospf 1  
network 10.X.1.0 0.0.0.7 area 0
```

---
## Step 5: Verification
### Ping Test
From East PC:

`ping 10.X.40.10`

Result:
- ✅ Successful ping from East PC to West PC

---
### Routing Table Verification
#### On Data Center Router

`show ip route`

Observed:
- OSPF routes (marked with **O**) for East and West networks
---
#### On East Router

`show ip route`

Observed:
- Route to West network learned via OSPF
---
#### On West Router

`show ip route`

Observed:
- Route to East network learned via OSPF
---
## Key Commands Learned
### OSPF Setup
```
router ospf 1  
network area 0
```
### Verification
```
show ip route  
show ip ospf neighbor
```

---
## Key Takeaways

- OSPF automatically builds routing tables using neighbor relationships
- Wildcard masks are critical for defining OSPF networks
- Dynamic routing is more scalable than static routing
- All routers must be in the same area (Area 0 in this lab)
- Verifying routing tables confirms correct OSPF operation