## Lab Context
In the previous Packet Tracer lab, all client IP addresses were assigned manually, which was time-consuming and error-prone. This lab extends that work by introducing a **centralized DHCP server** in Packet Tracer and configuring **DHCP relay** on the East-Core multilayer switch. The goal was to automatically assign IP addresses to all management, faculty, student, and lab devices while maintaining proper VLAN segmentation and routing.

This mirrors a real enterprise environment where DHCP is centralized and routers forward client broadcast requests.

---
## I. Review of Subnet Table (From Previous Lab)
The existing subnet/VLAN design from last week was reused. Each VLAN already had:
- A defined network
- A subnet mask
- A router (SVI) address on the East-Core switch
These values were required to correctly configure DHCP pools.
---
## II. DHCP Server Configuration (Packet Tracer)
### Rename the Server
- Selected the generic server device
- Renamed it to DHCP-01
---
### Enable DHCP Service
1. Clicked DHCP-01
2. Opened the **Services** tab
3. Selected DHCP
4. Turned the DHCP service ON
---
### Configure `serverPool` (VLAN 1 – Management)
`serverPool` is the default pool in Packet Tracer and **cannot be deleted**, so it was used for **VLAN 1 (Management)**.

Configured values:
- **Start IP Address:** `10.3.10.3`
- **Subnet Mask:** `255.255.255.0`
- **Default Gateway:** VLAN 1 router/SVI address (`10.3.10.1`)
- **DNS Server:** `0.0.0.0`
- **Maximum Users:** `250`
- **TFTP Server:** `0.0.0.0`

Click **Save** after configuration.

---
### Create DHCP Pools for User VLANs
For each VLAN, a new pool was created using the **Add** button.
#### FacStaff – VLAN 100
- **Pool Name:** `FacStaff`
- **Start IP Address:** `10.3.11.2`
- **Subnet Mask:** `255.255.255.0`
- **Default Gateway:** `10.3.11.1`
- **DNS Server:** `0.0.0.0`
- **Maximum Users:** `200`
- **TFTP:** `0.0.0.0`
---
#### Student – VLAN 110
- **Pool Name:** `Student`
- **Start IP Address:** `10.3.8.2`
- **Subnet Mask:** `255.255.254.0`
- **Default Gateway:** `10.3.8.1`
- **DNS Server:** `0.0.0.0`
- **Maximum Users:** `450`
- **TFTP:** `0.0.0.0`
---
#### Lab1 – VLAN 130
- **Pool Name:** `Lab1`
- **Start IP Address:** `10.3.12.2`
- **Subnet Mask:** `255.255.255.192`
- **Default Gateway:** `10.3.12.1`
- **DNS Server:** `0.0.0.0`
- **Maximum Users:** `35`
- **TFTP:** `0.0.0.0`
---
#### Lab2 – VLAN 140
- **Pool Name:** `Lab2`
- **Start IP Address:** `10.3.12.66`
- **Subnet Mask:** `255.255.255.192`
- **Default Gateway:** `10.3.12.65`
- **DNS Server:** `0.0.0.0`
- **Maximum Users:** `35`
- **TFTP:** `0.0.0.0`
Each pool was saved before moving to the next.
---
## III. Test DHCP on VLAN 1 (No Relay Required)
### Test Setup
- Added a workstation connected directly to **East-Core-Switch**
- Assigned port to **VLAN 1** (e.g. Fa0/4)
### Verification
- Opened workstation **IP Configuration**
- Selected **DHCP**
- Workstation successfully received:
  - IP address from `serverPool`
  - Correct subnet mask
  - Correct default gateway
Optional command-line verification:
```
ipconfig  
ipconfig /renew
```
This confirmed the DHCP server itself was functioning correctly.

---
## IV. Configure DHCP Relay (ip helper-address)
Because DHCP requests are broadcasts, VLANs 100, 110, 130, and 140 required **DHCP relay** on the routing device.
### East-Core-Switch Configuration
Enter configuration mode:
```
enable  
configure terminal
```
---
### VLAN 100 (FacStaff)
```
interface vlan 100  
ip helper-address 10.3.10.2  
exit
```
---
### VLAN 110 (Student)
```
interface vlan 110  
ip helper-address 10.3.10.2  
exit
```
---
### VLAN 130 (Lab1)
```
interface vlan 130  
ip helper-address 10.3.10.2  
exit
```
---
### VLAN 140 (Lab2)
```
interface vlan 140  
ip helper-address 10.3.10.2  
exit
```
Save configuration:
```
exit
copy running-configuration startup-configuration
```
---
## V. Configure Clients to Use DHCP
For all Admin, Faculty, Student, and Lab devices:
1. Open device **IP Configuration**
2. Change from **Static** to **DHCP**
Each device successfully received:
- An IP address from the correct VLAN pool
- Correct subnet mask
- Correct default gateway
---
## Final Verification
- Devices in the same VLAN could ping each other
- Devices in different VLANs could ping each other
- Inter-VLAN routing and DHCP relay both functioned correctly
---
## Key Takeaways
- DHCP dramatically simplifies client management
- Centralized DHCP scales much better than static IPs
- DHCP relay is essential in routed VLAN environments
- Testing incrementally prevents configuration confusion