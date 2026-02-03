## Lab Overview
The purpose of this lab was to gain hands-on experience with physically connecting Cisco networking equipment, accessing a router via a console connection, configuring IP addressing on router interfaces and end devices, and verifying network connectivity using basic testing tools. This lab also served as practice for console access, which will be used frequently when working with Cisco gear.

---

## Step 1: Physical Connections
I began by connecting all required networking equipment using Ethernet cables. I ensured that the Ethernet cables were plugged into the FastEthernet ports on the Cisco router and not the serial ports.

---

## Step 2: Console Access to Router
To configure the router, I accessed it through the console interface using a USB console cable and PuTTY.

Steps taken:
- Plugged the light blue console cable into a USB port on the workstation.
- Opened **Device Manager** on the workstation to identify which COM port the console cable was assigned to.
- Connected the other end of the console cable to the light blue **console port** on the Cisco 1841 router.
- Powered on the router.
- Opened **PuTTY** on the workstation.

PuTTY configuration:
- Connection Type: **Serial**
- Serial Line: **COM port identified in Device Manager**
- Speed (bits per second): **9600**
- Data bits: **8**
- Parity: **None**
- Stop bits: **1**
- Flow control: **None**

---

## Step 3: Router Interface IP Configuration
I configured the FastEthernet interfaces on the Cisco router with appropriate IP addresses corresponding to each subnet.
#### Enter privileged and Global Configuration Mode

```
enable
configure terminal
```
#### Configure FastEthernet0/0 (Foster Network)

```
interface FastEthernet0/0
ip address 192.168.3.1 255.255.255.0
no shutdown
exit
```
#### Configure FastEthernet0/1 (Skiff Network)

```
interface FastEthernet0/1
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
```
#### Save the configuration

```
exit
copy running-config startup-config
```
---

## Step 5: End Device Configuration
Using a bootable Kali Linux environment:
- One computer was configured with an IP address in the `192.168.3.0/24` subnet.
- One computer was configured with an IP address in the `192.168.1.0/24` subnet.
- Each device was configured with the router interface IP as its default gateway.

This allowed the router to route traffic between the two networks.

---

## Step 6: Connectivity Testing
To verify correct configuration:
- I initiated a ping from one computer to the other
- The ping was successful, confirming that:
  - Physical connections were correct
  - IP addressing was properly configured
  - The router was successfully routing traffic between the two subnets

---

## Results and Observations
- Console access using PuTTY was successful and straightforward once the correct COM port was identified.
- Proper subnet planning made interface configuration clear and organized.
- Successful ping results confirmed end-to-end connectivity across the router.
