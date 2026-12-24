---
id: LAB-003
type: lab
category: Networking
date: 2026-12-23
status: Completed
tags:
  - lab
  - networking
---

# LAB-003 - EtherChannel

**Date:** 2026-12-23  
**Category:** Networking  
**Status:** Completed

## Objective

Configure an EtherChannel between two Cisco switches using three physical Ethernet connections and the LACP (Link Aggregation Control Protocol) negotiation protocol.

## Environment

- **Hardware:** N/A
- **Software / Platform:** Cisco Packet Tracer
- **Devices:** 2x Cisco 2960 Switches

## Network Topology

Two Cisco 2960 switches connected using three Ethernet links aggregated into a single logical EtherChannel.

**Screenshot:** ![Topology.png](screenshots/Topology.png)

## IP Addressing

Not applicable. This lab focused on Layer 2 link aggregation.

## Configuration

- Configured three Ethernet interfaces on each switch using interface range commands.
- Configured the interfaces for trunking.
- Explicitly specified LACP using `channel-protocol lacp`.
- Assigned interfaces to EtherChannel group 1 using active mode.
- Applied matching configurations to both switches.

## Verification

**Tests performed:**

- Used `show etherchannel summary` to verify the aggregated links.
- Disconnected a physical Ethernet cable to test failover.

**Expected Result:** All three physical connections successfully aggregate into one logical link. Disconnecting one cable should leave the EtherChannel operational.

**Actual Result:** Successful. EtherChannel aggregation and failover were verified.

**Screenshots:**
- ![EtherChannelSummary.png](screenshots/EtherChannelSummary.png) — Aggregated link verification.
- ![failoverTest.png](screenshots/failoverTest.png) — Failover test results.

## Troubleshooting

Initially encountered an EtherChannel protocol configuration error. Investigated Cisco IOS commands and used `channel-protocol lacp` to explicitly specify LACP on the participating interfaces before assigning them to the channel group.

## Lessons Learned

- Gained practical experience configuring EtherChannel using LACP.
- Learned how multiple physical Ethernet connections can operate as one logical link.
- Understood how link aggregation provides redundancy and distributes traffic across multiple physical connections.
- Verified that EtherChannel maintains connectivity when an individual physical link fails.
- Gained additional familiarity with Cisco IOS interface range and EtherChannel configuration commands.

## Status

**Completed**

Successfully configured and verified a three-link LACP EtherChannel between two Cisco 2960 switches, including a physical link failure test.
