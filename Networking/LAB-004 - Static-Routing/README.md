---
id: LAB-004
type: lab
category: Networking
date: 2026-12-23
status: Completed
tags:
  - lab
  - networking
---

# LAB-004 - Static Routing

> [!info] Lab Details  
> **Date:** 2026-12-23  
> **Category:** Networking  
> **Status:** Completed

## Objective

Configure static routing between two separate LANs connected through an ISP router. Establish end-to-end connectivity and gain practical experience with static route configuration and troubleshooting.

An IPsec site-to-site VPN was also considered as an extension but was deferred.

## Environment

- **Hardware:** N/A (simulated environment)
    
- **Software / Platform:** Cisco Packet Tracer
    
- **Devices:**
    
    - 1 ISP router
        
    - 2 network routers
        
    - 2 Cisco Catalyst 3650 switches
        
    - 2 PCs
        

## Network Topology

Two separate LANs connected through an ISP router, with static routes configured to enable communication between them.

![Toplogy.png](screenshots/Topology.png)
## IP Addressing

|Network|Subnet|
|---|---|
|LAN A|`192.168.1.0/24`|
|LAN B|`192.168.2.0/24`|
|WAN A|`12.34.56.0/30`|
|WAN B|`23.45.67.0/30`|

## Configuration

- Configured basic connectivity within both LANs.
    
- Assigned IP addresses to router interfaces.
    
- Configured static routes to provide connectivity between the two LANs through the ISP router.
    
- Verified that directly connected networks were reachable without additional static routes.
    

## Verification

|Test|Expected Result|Actual Result|
|---|---|---|
|PC1 to PC2 ping|Successful connectivity across both LANs|Successful|
|PC2 to PC1 ping|Successful connectivity across both LANs|Successful|

End-to-end connectivity was established using static routing.

## Troubleshooting

- **Incorrect default gateway:** PC2 initially could not communicate beyond its local network. The issue was traced to a mistyped default gateway (`192.68.1.254` instead of `192.168.2.254`). Correcting the address restored connectivity.
    
- **Unnecessary static routes:** Additional routes for WAN networks were initially considered but proved unnecessary because those networks were already directly connected or reachable through existing routing.
    

### Deferred Work

An IPsec site-to-site VPN was initially planned. Packet Tracer's security feature limitations prevented implementation without additional licensing. This portion of the lab was deferred for future experimentation on physical hardware or another network emulation platform.

## Lessons Learned

- Static routes provide explicit paths to remote networks without requiring a dynamic routing protocol.
    
- Directly connected networks are automatically added to a router's routing table.
    
- End devices require an accurate default gateway to communicate with remote networks.
    
- Troubleshooting connectivity layer by layer helps isolate addressing and routing problems.
    
- Static routing can be useful in smaller or predictable network environments where dynamic routing is unnecessary.
    

## Status

**Completed:** Static routing and end-to-end connectivity between both LANs.

**Deferred:** IPsec site-to-site VPN configuration.

## Files

- **Screenshots:** 
	- ![Pingtest.png](screenshots/Pingtest.png)
    


