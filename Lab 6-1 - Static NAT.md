## Lab Overview

This lab introduced Static Network Address Translation (NAT) and demonstrated how a private internal server can be made accessible from an external network using a fixed public IP address. The scenario simulated a common enterprise use case: publishing an internal web server to outside users while keeping internal addressing private.

In this lab, a web server with a private IP address (`10.0.0.2`) was statically mapped to a public IP address (`50.0.0.1`) on Router 1. External clients on the `30.0.0.0/8` network accessed the server using the public address.

---
## Network Goal
- **Inside (Private) Server:** `10.0.0.2`
- **Public (NAT) Address:** `50.0.0.1`
- **External Client Network:** `30.0.0.0/8`
- **NAT Device:** Router 1 (R1)

The objective was to make `10.0.0.2` reachable as `50.0.0.1`.

---
## Initial Router Configuration

### Router 1 (R1) – Inside Network and WAN
```
enable  
configure terminal  
hostname R1

interface fastEthernet0/0  
ip address 10.0.0.1 255.0.0.0  
no shutdown  
exit

interface serial0/0/0  
ip address 20.0.0.2 255.0.0.0  
no shutdown  
exit
```

---
### Router 0 (R0) – External Network
```
enable  
configure terminal  
hostname R0

interface fastEthernet0/0  
ip address 30.0.0.1 255.0.0.0  
no shutdown  
exit

interface serial0/0/0  
ip address 20.0.0.1 255.0.0.0  
clock rate 64000  
bandwidth 64  
no shutdown  
exit
```

---
## Static Routing Configuration

### On Router 1
```
ip route 30.0.0.0 255.0.0.0 20.0.0.1
```
### On Router 0
```
ip route 50.0.0.0 255.0.0.0 20.0.0.2
```

These routes ensured connectivity between networks and allowed Router 0 to forward traffic destined for the NAT address to Router 1.

---
## Pre-NAT Connectivity Testing

From the PCs:
- Successfully pinged:
  - `20.0.0.1`
  - `30.0.0.1`

Tested connectivity to the internal server:
```
ping 10.0.0.2
```

Result:
- Ping failed (expected)
- No route existed from the external network to the private address

This confirmed the need for NAT.

---
## Static NAT Configuration on Router 1

### Step 1: Define NAT Inside and Outside Interfaces

```
interface fastEthernet0/0  
ip nat inside  
exit

interface serial0/0/0  
ip nat outside  
exit
```

- **Inside interface:** LAN-facing interface connected to the private server
- **Outside interface:** WAN-facing interface connected to external networks

---
### Step 2: Create Static NAT Mapping

```
ip nat inside source static 10.0.0.2 50.0.0.1
```

This command created a permanent one-to-one mapping:
- Inside local: `10.0.0.2`
- Inside global: `50.0.0.1`

---
## Post-NAT Verification
### Connectivity Test
From a PC on the `30.0.0.0/8` network:
```

ping 50.0.0.1

```

Result:
- Ping successful

---
### Application Test
- Opened a web browser on the PC
- Navigated to:

`http://50.0.0.1/`

Result:
- Web page loaded successfully from the internal server

This confirmed that Static NAT was functioning correctly.

---
## Key NAT Concepts Demonstrated

- Static NAT provides a **permanent one-to-one mapping**
- NAT hides internal private addresses from external networks
- Inside/Outside designation is required for NAT to function
- Routing must be correct for NAT traffic to succeed
- External users never see the internal IP address

---
## Key Takeaways

- Static NAT is ideal for servers that must be reachable from outside networks
- NAT depends on **both routing and interface roles**
- Static NAT mappings do not expire
- This lab mirrors real-world publishing of internal web services
- Understanding NAT behavior is foundational for firewall and security labs