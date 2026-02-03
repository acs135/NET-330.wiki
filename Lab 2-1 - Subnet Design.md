## Lab Overview
This lab focused on designing a scalable school network using VLANs and subnetting, then implementing the design in Cisco Packet Tracer. The lab covered IP address planning, VLAN creation, access port configuration, trunking, multilayer switching, and inter-VLAN routing. The final goal was full connectivity across all VLANs using a routed core switch.

---
## Network Addressing Design

Assigned base network:
- **10.3.0.0/16**
### Addressing Table
|VLAN|VLAN_NAME|Hosts Needed|Network|Netmask|Router Address|
| --- | --- | --- | --- | --- | --- |
|200|StuWireless|900|/22|255.255.252.0|10.3.0.1|
|210|FSWireless|650|/22|255.255.252.0|10.3.4.1|
|110|Student|450|/23|255.255.254.0|10.3.8.1|
|1|Management|250|/24|255.255.255.0|10.3.10.1|
|100|FacStaff|200|/24|255.255.255.0|10.3.11.1|
|130|StuLab1|35|/26|255.255.255.192|10.3.12.1|
|140|StuLab2|35|/26|255.255.255.192|10.3.12.65|

---
## Step 1: Edge Switch Configuration

### Create VLANs (All Edge Switches)
```
enable  
configure terminal  
vlan 100  
name FacStaff  
vlan 110  
name Student  
exit
```
### Additional VLANs (Specific Switches)
#### East-Edge-02 only
```
vlan 130  
name StuLab1  
exit
```
#### West-Edge-02 only
```
vlan 140  
name StuLab2  
exit
```
---
### Assign Access Ports
#### Faculty/Staff – Ports 4–12
```
interface range FastEthernet0/4-12  
switchport mode access  
switchport access vlan 100  
exit
```
#### Students – Ports 13–20
```
interface range FastEthernet0/13-20  
switchport mode access  
switchport access vlan 110  
exit
```
#### East-Edge-02 Lab 1 – Ports 21–24
```
interface range FastEthernet0/21-24  
switchport mode access  
switchport access vlan 130  
exit
```
#### West-Edge-02 Lab 2 – Ports 21–24
```
interface range FastEthernet0/21-24  
switchport mode access  
switchport access vlan 140  
exit
```
---
## Step 2: End Device Configuration
### Faculty/Staff PCs (VLAN 100)
- IP: `10.3.11.x`
- Mask: `255.255.255.0`
- Gateway: `10.3.11.1`
### Student PCs (VLAN 110)
- IP: `10.3.8.x`
- Mask: `255.255.254.0`
- Gateway: `10.3.8.1`
### Lab PCs
- VLAN 130: `10.3.12.0/26`
- VLAN 140: `10.3.12.64/26`
Devices were connected using copper straight-through cables to the correct access ports.
---
### Verification (Step 1)
- Ping successful within same VLAN on same switch
- Ping fails between different VLANs
- Ping fails across switches
---
## Step 3: Configure Trunking
### Core Switch VLAN Setup
```
enable  
configure terminal  
vlan 100  
vlan 110  
vlan 130  
vlan 140  
exit
```
### Core Switch Trunk Ports
```
interface range FastEthernet0/1-2  
switchport mode trunk  
switchport trunk allowed vlan 100,110,130,140  
exit
```
### Edge Switch Trunk Port
```
interface FastEthernet0/1  
switchport mode trunk  
switchport trunk allowed vlan 100,110,130,140  
exit
```
---
## Step 4: Connect Edge Switches to Core
- Used **copper crossover cables**
- Connected Edge `Fa0/1` → Core `Fa0/1` or `Fa0/2`
### Verification
- Devices on the same VLAN but different switches can now ping
---
## Step 5: Enable Routing on EAST-Core Switch
### Enable Layer 3 Routing
```
enable  
configure terminal  
ip routing
```
### Configure VLAN Interfaces (SVIs)
#### VLAN 100
```
interface vlan 100  
ip address 10.3.11.1 255.255.255.0  
no shutdown  
exit
```
#### VLAN 110
```
interface vlan 110  
ip address 10.3.8.1 255.255.254.0  
no shutdown  
exit
```
#### VLAN 130
```
interface vlan 130  
ip address 10.3.12.1 255.255.255.192  
no shutdown  
exit
```
#### VLAN 140
```
interface vlan 140  
ip address 10.3.12.65 255.255.255.192  
no shutdown  
exit
```
---
### Verification
- Devices in different VLANs on EAST side can ping each other
---
## Step 6: East–West Core Trunk
### Configure Trunk Ports
```
interface GigabitEthernet0/1  
switchport mode trunk  
switchport trunk allowed vlan 100,110,130,140  
exit
```
(Repeated on both East-Core and West-Core switches)
- Connected with copper crossover cable
---
## Final Verification
-  All devices can ping across VLANs
- All devices can ping across East and West switches
- Full Layer 2 and Layer 3 connectivity confirmed
---
## Results and Observations
- Proper subnet design made VLAN routing straightforward
- Trunking was required before inter-switch VLAN communication worked
- `ip routing` was critical to enable inter-VLAN routing on the core switch
- SVIs replaced the need for a physical router
---
## Key Takeaways
- VLANs provide logical segmentation and security
- Trunk ports allow VLANs to span switches
- Multilayer switches can replace routers for internal routing
- Verification at each stage prevents configuration errors from compounding