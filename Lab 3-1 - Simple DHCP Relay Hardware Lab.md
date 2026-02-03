## Lab Context
This lab builds directly on the previous weeks’ routed two-subnet lab using the Cisco router and two LANs (Foster and Skiff). Previously, all IP addressing was statically assigned. In this extension, DHCP was introduced on the Skiff network and DHCP relay (ip helper-address) was configured on the router to allow the Foster device to obtain an IP address dynamically from a DHCP server located on a different subnet.

This lab reinforced both Cisco IOS configuration and Linux-based DHCP server setup.

---
## Network Topology Overview
- **Router:** Cisco 1841
- **Switches:** Small Netgear switches (acting as access switches)
- **Foster Network:** `192.168.3.0/24`
- **Skiff Network:** `192.168.1.0/24`
- **DHCP Server:** Skiff Server (Kali Linux)
- **DHCP Relay:** Cisco 1841 router
---
## Step 1: Physical Connections
- Connected Ethernet cables between:
  - Foster switch ↔ Cisco 1841 FastEthernet interface
  - Skiff switch ↔ Cisco 1841 FastEthernet interface
- Verified Ethernet ports were used (not serial interfaces).
- Did **not** connect Foster laptop or Skiff server to switches yet.
---
## Step 2: Console Access to Cisco 1841
Console access was performed the same way as in previous labs.
### Console Setup
- USB console cable connected to workstation
- COM port identified using **Device Manager**
- Console cable connected to router console port
- Router powered on
- PuTTY configured with:
  - Connection type: Serial
  - Speed: 9600
  - Data bits: 8
  - Parity: None
  - Stop bits: 1
  - Flow control: None

After pressing **Enter**, Cisco IOS access was available.

---
## Step 3: Router Interface IP Configuration
### Enter Configuration Mode
```
enable  
configure terminal
```
### Foster Interface
```
interface FastEthernet0/0  
ip address 192.168.3.1 255.255.255.0  
no shutdown  
exit
```
### Skiff Interface
```
interface FastEthernet0/1  
ip address 192.168.1.1 255.255.255.0  
no shutdown  
exit
```
At this point, static routing between the two subnets was functional, matching the previous lab.

---
## Step 4: DHCP Server Setup on Skiff Server (Kali Linux)
### Initial Network State
- Skiff Server remained temporarily connected to the **Ireland network**
- Internet connectivity verified
### Update System
```
sudo apt update
```
### Install DHCP Server
```
sudo apt install isc-dhcp-server
```
---
### Move Server to Skiff Network
- Disconnected Skiff server from Ireland network
- Connected to Skiff switch
- Assigned a **static IP** on Skiff subnet
```
sudo ip addr add 192.168.1.100/24 dev eth0  
sudo ip link set eth0 down  
sudo ip link set eth0 up  
ip addr show eth0
```
---
## Step 5: DHCP Server Configuration
### Configure Interface Binding
Edit:
```
sudo nano /etc/default/isc-dhcp-server
```
Set:
```
INTERFACESv4="eth0"
```
---
### Configure DHCP Scopes
Edit:
```
sudo nano /etc/dhcp/dhcpd.conf
```
Added to the bottom of the file:
```
subnet 192.168.1.0 netmask 255.255.255.0 {  
range 192.168.1.200 192.168.1.205;  
option routers 192.168.1.1;  
}

subnet 192.168.3.0 netmask 255.255.255.0 {  
range 192.168.3.200 192.168.3.205;  
option routers 192.168.3.1;  
}
```
---
### Start DHCP Server
```
sudo systemctl start isc-dhcp-server  
sudo systemctl status isc-dhcp-server
```
Status showed **active (running)**, confirming the DHCP server was operational.

---
## Step 6: Configure DHCP Relay on Cisco Router
To allow DHCP requests from Foster to reach the Skiff DHCP server, an **ip helper-address** was configured.
### Foster Interface DHCP Relay
```
configure terminal  
interface FastEthernet0/0  
ip helper-address 192.168.1.100  
exit  
```
This enabled the router to forward DHCP broadcast requests to the remote DHCP server.

---
## Step 7: Foster Laptop DHCP Test
### Configure Foster Laptop for DHCP
- Network interface set to DHCP
- Laptop connected to Foster switch
Verify IP assignment:
```
ip addr
```
The Foster laptop received:
- IP address in `192.168.3.200–205` range
- Default gateway `192.168.3.1`
---
### Connectivity Test
```
ping 192.168.1.100
```
Ping to Skiff server was successful, confirming:
- DHCP relay was working
- Routing between subnets was functional
- Correct gateway assignment via DHCP
---
## Step 8: DHCP Lease Verification (Skiff Server)
Checked DHCP lease file:
```
cat /var/lib/dhcp/dhcpd.leases
```
Observed a lease entry for the Foster laptop in the `192.168.3.0/24` subnet.

---
## Results and Observations
- DHCP does not cross routers by default and requires a relay agent
- `ip helper-address` is critical for enterprise DHCP designs
- Centralized DHCP servers can service multiple networks
- Kali Linux is fully capable of acting as a DHCP server in lab environments
---
## Key Takeaways
- DHCP relay is essential in routed enterprise networks
- Routers act as intermediaries for broadcast-based protocols
- Incrementally extending previous labs mirrors real-world network evolution
- Verification at each stage simplifies troubleshooting