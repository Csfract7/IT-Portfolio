# Homelab Infrastructure

## Project Overview

This repository documents the development, configuration, and expansion of my personal homelab environment. It serves as a practical learning environment for networking, systems administration, virtualization, and infrastructure management.

The project combines real-world network infrastructure with virtualized systems and services, providing opportunities to apply theoretical knowledge through hands-on implementation, testing, and troubleshooting.

## Objectives

The primary objective is to develop practical experience with networking and IT infrastructure by designing, implementing, and maintaining a functional homelab.

Areas of focus include:

- Understanding and implementing network architecture.
- Configuring network services and infrastructure.
- Exploring virtualization and server administration.
- Implementing network segmentation and security controls.
- Developing troubleshooting and diagnostic skills.
- Maintaining technical documentation of configurations and changes.

## Network Topology

The current environment uses a Small Office/Home Office (SOHO) network architecture.

The network serves as the foundation for future infrastructure additions, including virtualized servers, network storage, segmented network environments, and additional network services.

See the network topology documentation for physical and logical network diagrams.

## Infrastructure

This section documents the physical and virtual components that make up the homelab.

| Component | Purpose |
|---|---|
| Edge Router | Internet connectivity and network routing |
| Wireless Access Point | Wireless network connectivity |
| Hypervisor | Virtual machine hosting and management |
| Linux Virtual Machine | Linux administration and server services |
| Client Devices | Network connectivity and testing |

Additional infrastructure details will be documented as the environment expands.

## Implemented Services

A record of currently configured and operational services.

| Service | Description | Status |
|---|---|---|
| Proxmox VE | Bare-metal virtualization platform | Active |
| Ubuntu Server | Linux virtual machine | Active |
| SSH | Remote server administration | Active |
| DHCP Reservation | Consistent addressing for infrastructure | Active |

## Planned Implementations

The following projects represent areas of continued development:

- **VLAN Segmentation:** Separate IoT devices, printers, and trusted clients into dedicated network segments.
- **Dedicated DHCP Server:** Explore centralized DHCP management.
- **Network Storage:** Implement a NAS for centralized storage and backups.
- **Firewall and Routing:** Explore dedicated firewall and routing solutions.
- **VPN:** Configure and test an IPsec VPN tunnel using ESP.
- **Link Aggregation:** Experiment with LAG and redundancy.
- **Network Monitoring:** Explore infrastructure monitoring and diagnostic tools.

## Documentation

Documentation is organized by infrastructure component and implementation.

Where applicable, individual projects include:

- Objectives and implementation requirements.
- Network topology and addressing information.
- Configuration procedures.
- Verification and testing results.
- Troubleshooting notes.
- Lessons learned.

## Security and Sanitization

Public documentation is sanitized to protect the security and privacy of the underlying network.

Sensitive information, including identifying device details, credentials, hardware identifiers, and actual public-facing network information, is excluded or generalized.

Diagrams and documentation retain the technical relationships necessary to understand the architecture without exposing unnecessary operational details.
