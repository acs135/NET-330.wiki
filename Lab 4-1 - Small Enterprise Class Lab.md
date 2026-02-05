## Lab Overview
This lab focused on building a **small enterprise network** in Packet Tracer using multilayer switching, VLAN segmentation, trunking, and inter-VLAN routing. The goal was to simulate a realistic clinic/admin environment across multiple locations (West, Central, East) and verify connectivity between devices in different VLANs through proper Layer 3 configuration.

---
## Network Design Summary
### VLAN Assignments

| VLAN Name         | VLAN ID | Network         | Default Gateway |
| ----------------- | ------- | --------------- | --------------- |
| West Clinic       | 100     | 192.168.10.0/24 | 192.168.10.1    |
| West Admin        | 110     | 192.168.11.0/24 | 192.168.11.1    |
| Central Clinic    | 200     | 192.168.20.0/24 | 192.168.20.1    |
| Central Admin     | 210     | 192.168.21.0/24 | 192.168.21.1    |
| East Clinic       | 300     | 192.168.30.0/24 | 192.168.30.1    |
| East Admin        | 310     | 192.168.31.0/24 | 192.168.31.1    |
| Backbone (future) | 50      | 192.168.50.0/24 | N/A             |

---
## Step 1: Configure the Multilayer Switch (MLS)

### Set Hostname
```
enable  
configure terminal  
hostname West-MLS
```

---
### Enable Layer 3 Routing
```
ip routing
```

This allowed the multilayer switch to perform routing between VLANs without an external router.

---
### Create VLANs (CLI Only)
```
vlan 100  
name West_Clinic  
vlan 110  
name West_Admin  
```

---
### Configure VLAN Interfaces (SVIs)

These VLAN interfaces act as **default gateways** for each VLAN.

```
interface vlan 100  
ip address 192.168.10.1 255.255.255.0  
no shutdown  
exit

interface vlan 110  
ip address 192.168.11.1 255.255.255.0  
no shutdown  
exit
```

---
## Step 2: Configure Trunk Ports (MLS to Edge Switches)

Before enabling trunking, **encapsulation had to be explicitly set**.

```
interface GigabitEthernet0/1  
switchport trunk encapsulation dot1q  
switchport mode trunk  
exit

interface GigabitEthernet0/2  
switchport trunk encapsulation dot1q  
switchport mode trunk  
exit
```

---
### Save Configuration
```
copy running-config startup-config
```

---
## Step 3: Configure Edge Switches
### Set Hostname
```
enable  
configure terminal  
hostname North-West-Wing-SW

enable
configure terminal
hostname South-West-Wing-SW
```

---
### Create VLANs
```
vlan 100  
name West_Clinic  
vlan 110  
name West_Admin  
exit
```

---
### Assign Access Ports

```
interface range FastEthernet0/1-10  
switchport mode access  
switchport access vlan 100  
exit

interface range FastEthernet0/11-20  
switchport mode access  
switchport access vlan 110  
exit
```

---
### Configure Trunk Port to MLS
```
interface GigabitEthernet0/1  
switchport trunk encapsulation dot1q  
switchport mode trunk  
exit
```

---
### Save Configuration
```

copy run start

```

---
## Step 4: Attach and Configure End Devices

- Attached a PC to each Wing-SW
- Assigned static IP addresses appropriate to VLAN and subnet
### Clinic PC (VLAN 100)
- IP: `192.168.10.5`
- Mask: `255.255.255.0`
- Gateway: `192.168.10.1`
### Admin PC (VLAN 110)
- IP: `192.168.11.5`
- Mask: `255.255.255.0`
- Gateway: `192.168.11.1`

---
## Verification and Testing
### Connectivity Test
- Successfully pinged **Clinic PC on North switch** to **Admin PC on South switch**
- Confirmed:
  - VLANs were correctly configured
  - Trunking was functioning
  - Inter-VLAN routing was operational on the MLS

---
## New Cisco Commands Learned

- `switchport trunk encapsulation dot1q` - I Forgot about this one when I was configuring trunk ports, it just enables vlan tagging.

---
## Key Takeaways

- Multilayer switches can replace routers for internal VLAN routing