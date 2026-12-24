---
id: LAB-002
type: lab
category: Networking
date: 2026-12-23
status: Completed
tags:
  - lab
  - networking
---

# LAB-002 - DHCP

**Date:** 2026-12-23  
**Category:** Networking  
**Status:** Completed

## Objective

Configure a centralized DHCP server to dynamically assign IP addresses to devices across two separate subnets. Implement DHCP relay to allow clients on a remote subnet to communicate with the DHCP server.

## Environment

- **Hardware:** N/A
    
- **Software / Platform:** Cisco Packet Tracer
    
- **Devices:**
    
    - Cisco 2911 Router
        
    - 2x Cisco 2960 Switches
        
    - 1x Server
        
    - Multiple PCs and laptops
        

## Network Topology

Two separate subnets connected through a Cisco 2911 router. One subnet contains the centralized DHCP server, while the router provides DHCP relay functionality for the second subnet.

**Screenshot:** ![NetworkTopologyLab2.png](screenshots/NetworkTopologyLab2.png)

## IP Addressing

|Device / Network|IP Address|Subnet Mask|
|---|---|---|
|Router G0/0|192.168.1.1|255.255.255.0|
|Router G0/1|192.168.2.1|255.255.255.0|
|DHCP Server|192.168.1.10|255.255.255.0|
|Network A|192.168.1.0/24|/24|
|Network B|192.168.2.0/24|/24|
|DHCP Pool A Start|192.168.1.50|255.255.255.0|
|DHCP Pool B Start|192.168.2.50|255.255.255.0|

## Configuration

- Configured two separate /24 subnets using the router's Gigabit Ethernet interfaces.
    
- Assigned the DHCP server a static IP address of `192.168.1.10`.
    
- Configured two DHCP scopes on the server, one for each subnet.
    
- Configured DHCP relay on the router's interface connected to Network B using the server's IP address.
    
- Configured default gateways for the DHCP server and network clients.
    

## Verification

**Tests performed:**

- Used Packet Tracer Simulation Mode to observe DHCP traffic.
    
- Tested connectivity between subnets using ICMP ping.
    
- Requested DHCP leases from endpoint devices on both networks.
    
- Verified that clients on both subnets successfully received dynamically assigned IP addresses.
    

**Expected Result:** All endpoint devices receive DHCP addresses from the appropriate subnet pool, regardless of which network they are connected to.

**Actual Result:** Successful. Devices on both networks received DHCP addresses, and inter-subnet connectivity was verified.

**Screenshots:**

- ![DHCP-Pools.png](screenshots/DHCP-Pools.png)
    
- ![DORA-Discover.png](screenshots/DORA-Discover.png)
      
- ![DORA-Offer.png](screenshots/DORA-Offer.png)
      
- ![DORA-Request.png](screenshots/DORA-Request.png)
      
- ![DORA-Acknowledge.png](screenshots/DORA-Acknowledge.png)
      
- ![DORA-DHCP-Relay.png](screenshots/DORA-DHCP-Relay.png)
      
- ![DORA-DHCP-Relay2.png](screenshots/DORA-DHCP-Relay2.png)

## Troubleshooting

**1. Default DHCP Pool Conflict**

Packet Tracer's default DHCP pool interfered with the custom DHCP scopes. A workaround found through online research was to reduce the default pool's maximum number of users to zero, allowing the custom pools to assign addresses correctly.

**2. Missing Default Gateway**

Initially, devices outside the DHCP server's subnet could not successfully communicate with the server. The issue was traced to missing default gateway configurations on the DHCP server and a statically configured troubleshooting PC. Assigning the appropriate gateways restored inter-subnet connectivity and allowed DHCP relay to function.

**3. DHCP Relay Configuration**

Referenced Cisco IOS documentation to identify the appropriate command for configuring DHCP relay (`ip helper-address`). This was configured on the router interface connected to the subnet without the DHCP server.

## Lessons Learned

- Gained practical experience configuring DHCP scopes and centralized address assignment.
    
- Learned how DHCP relay allows clients on separate subnets to communicate with a centralized DHCP server.
    
- Reinforced the importance of default gateways for communication between different subnets.
    
- Practiced troubleshooting network connectivity before investigating higher-level services.
    
- Used Packet Tracer Simulation Mode to observe DHCP traffic and investigate the DORA process.
    
- Gained additional familiarity with Cisco IOS configuration through the CLI.
    

## Status

**In Progress**

Core DHCP configuration, relay functionality, and inter-subnet connectivity have been successfully tested. Further documentation of individual DORA packet exchanges is remaining.


