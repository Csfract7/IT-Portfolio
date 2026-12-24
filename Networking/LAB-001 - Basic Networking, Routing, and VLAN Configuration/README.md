---
id: LAB-001
type: lab
category: Networking
date: 2026-12-22
status: Completed
tags:
  - lab
  - networking
---

# Basic Networking, Routing, and VLAN Configuration

## Objective
Build and configure a simulated network environment to practice fundamental networking concepts, device addressing, routing, VLAN segmentation, and communication between separate network segments.

## Environment
- Cisco Packet Tracer 
- Cisco 2911 Router
- Cisco 2960 Switch
- Four PCs
- One network printer

## Network Topology
A simulated network consisting of end-user devices, a network printer, a managed switch, and a router.

The network was expanded to include multiple VLANs and inter-VLAN routing.

**VLAN assignments:**
- VLAN 10 – Workstations
- VLAN 20 – Workstations
- VLAN 30 – Network printer

*![Topology](screenshots/Screenshot 2026-12-22 205138.png)*

## IP Addressing
Devices were configured with static IP addressing and appropriate subnet and gateway settings.

Separate network segments were used for the individual VLANs.

## Configuration

- Configured basic network connectivity between end devices.
- Practiced IP addressing and default gateway configuration.
- Configured routing between separate networks.
- Created VLANs 10, 20, and 30.
- Assigned switch ports to their respective VLANs.
- Configured trunk connectivity between the switch and router.
- Implemented router-on-a-stick for inter-VLAN routing.

## Verification

- Tested connectivity between network devices.
- Verified VLAN assignments.
- Tested communication between devices in separate VLANs.
- Verified inter-VLAN routing functionality.

## Troubleshooting

**Incorrect default gateway:** Initial routing tests failed because of an incorrectly configured gateway. Correcting the gateway restored connectivity.

**Initial ping failure:** Observed that the first ping could fail while ARP resolution occurred. Subsequent connectivity testing helped distinguish address-resolution behavior from persistent connectivity problems.

## Lessons Learned

- Understanding the relationship between IP addresses, subnets, and default gateways.
- How routers facilitate communication between separate networks.
- How VLANs logically segment devices on the same physical switching infrastructure.
- How trunk links carry traffic for multiple VLANs.
- How router-on-a-stick enables inter-VLAN communication.
- How ARP resolution affects initial network connectivity tests.

## Status
Completed
