## Lab Overview

This lab focused on configuring **Port Address Translation (PAT)**, also known as **NAT Overload**, to allow multiple internal hosts to share a single public IP address when accessing external networks. Unlike static or dynamic NAT, PAT conserves public IPv4 space by using **TCP/UDP port numbers** to uniquely identify sessions.

In this scenario, all internal PCs on the `192.168.0.0/24` network accessed an external web server using **one shared public IP address: `30.0.0.120`**.

---
## Network Design Summary

- **Inside (Private) Network:** `192.168.0.0/24`
- **Inside Gateway:** `192.168.0.1`
- **Outside (Public) IP Pool:** `30.0.0.120` (single address)
- **External Server:** `20.0.0.2`
- **NAT Device:** Router 1 (R1)

Router 1 performed PAT. Router 2 represented the external network.

---
## Router Interface Configuration

### Router 1 (NAT Router)

```
enable  
configure terminal

interface FastEthernet0/0  
ip address 192.168.0.1 255.255.255.0  
no shutdown  
exit

interface Serial0/0/0  
ip address 30.0.0.1 255.0.0.0  
no shutdown  
exit
```

---
### Router 2 (External Router)

```
enable  
configure terminal

interface FastEthernet0/0  
ip address 20.0.0.1 255.0.0.0  
no shutdown  
exit

interface Serial0/0/0  
ip address 30.0.0.2 255.0.0.0  
no shutdown  
exit
```

---
## Routing Configuration
### Default Route on Router 1
Router 1 was configured with a **gateway of last resort** pointing to Router 2.

```
ip route 0.0.0.0 0.0.0.0 30.0.0.2
```

At this stage:
- PCs could not reach the external server
- `ping 20.0.0.2` failed (expected)

This confirmed routing alone was insufficient without NAT.

---
## PAT Configuration on Router 1

### Step 1: Define Inside and Outside Interfaces

```
interface FastEthernet0/0  
ip nat inside  
exit

interface Serial0/0/0  
ip nat outside  
exit
```

- Inside interface: faces the private LAN
- Outside interface: faces the public network

---
### Step 2: Create NAT Pool (Single Public IP)

```
ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```

This pool contained **one public IP address**.

---
### Step 3: Create Access List for Internal Hosts

```
access-list 1 permit 192.168.0.0 0.0.0.255
```

This ACL defined which internal IP addresses were allowed to use PAT.

---
### Step 4: Enable PAT (Overload)

```
ip nat inside source list 1 pool test overload
```

This command:
- Linked ACL 1 to NAT pool `test`
- Enabled port overload so **many hosts** could share one IP

---
## Verification and Testing
### Client Testing
- Multiple PCs opened a browser
- Accessed the web server at:

`http://20.0.0.2/`

Result:
- All clients successfully accessed the server simultaneously

---
### NAT Translation Table Verification

On Router 1:
```
show ip nat translations
```

Example output:
```
Pro Inside global Inside local Outside local Outside global  
icmp 30.0.0.120:1 192.168.0.7:1 20.0.0.2:1 20.0.0.2:1  
icmp 30.0.0.120:2 192.168.0.7:2 20.0.0.2:2 20.0.0.2:2  
icmp 30.0.0.120:3 192.168.0.7:3 20.0.0.2:3 20.0.0.2:3
```

This demonstrated how PAT uses **port numbers** to uniquely identify sessions.

---
## Key Takeaways

- PAT allows thousands of internal hosts to share one public IP
- Ports are used to track individual connections
- PAT is the most common form of NAT on the Internet
- NAT depends on proper routing and interface roles
- `show ip nat translations` is critical for troubleshooting