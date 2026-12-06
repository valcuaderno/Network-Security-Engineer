# Week 1 – Lab 1: Enterprise Switching Foundations

## 1. Project Overview

This lab demonstrates the configuration and verification of an enterprise Layer 2 switching environment using Cisco IOL Layer 2 switches in EVE-NG.

The primary focus is VLAN segmentation, 802.1Q trunking, Rapid Per-VLAN Spanning Tree Plus (Rapid PVST+), Layer 2 redundancy, STP failover and recovery, and MAC address learning.

**Project Type:** Personal Home Lab  
**Simulator:** EVE-NG  
**Virtualization:** VMware Workstation Pro  
**Technology:** Cisco Layer 2 Switching

---

## 2. Objectives

- Configure and verify VLANs.
- Assign switch access ports to appropriate VLANs.
- Configure IEEE 802.1Q trunk links.
- Implement Rapid PVST+.
- Configure and verify the STP Root Bridge.
- Understand redundant Layer 2 paths.
- Simulate a network link failure.
- Verify STP failover and recovery.
- Test same-VLAN connectivity and inter-VLAN isolation.
- Examine dynamic MAC address learning.

---

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Network Simulator | EVE-NG |
| Virtualization Platform | VMware Workstation Pro |
| Switches | 3 Cisco IOL Layer 2 |
| End Devices | 4 VPCS |
| Spanning Tree Protocol | Rapid PVST+ |
| Trunk Encapsulation | IEEE 802.1Q |

### Network Devices

| Device | Role |
|---|---|
| S1-CORE | Core Switch / STP Root Bridge |
| S2-ACCESS-A | Access Switch |
| S3-ACCESS-B | Access Switch |
| PC1–PC4 | End Devices |

---

## 4. Network Topology

The lab uses three interconnected switches with a redundant trunk connection between S2 and S3.

![Network Topology](topology.png)

### Switch Connections

| Source | Interface | Destination | Interface |
|---|---|---|---|
| S1-CORE | E0/0 | S2-ACCESS-A | E0/0 |
| S1-CORE | E0/1 | S3-ACCESS-B | E0/0 |
| S2-ACCESS-A | E0/3 | S3-ACCESS-B | E0/3 |

### End Device Connections

| Switch | Interface | End Device | VLAN |
|---|---|---|---|
| S2-ACCESS-A | E0/1 | PC1 | 10 |
| S2-ACCESS-A | E0/2 | PC3 | 20 |
| S3-ACCESS-B | E0/1 | PC2 | 10 |
| S3-ACCESS-B | E0/2 | PC4 | 30 |

---

## 5. VLAN Configuration and IP Addressing

Three VLANs were created to logically segment the network.

### VLAN Table

| VLAN ID | VLAN Name | Purpose |
|---|---|---|
| 10 | USERS | User devices |
| 20 | SERVERS | Server network |
| 30 | MANAGEMENT | Management network |

### IP Addressing Plan

| Device | VLAN | IP Address | Subnet Mask |
|---|---|---|---|
| PC1 | 10 | 192.168.10.11 | 255.255.255.0 |
| PC2 | 10 | 192.168.10.12 | 255.255.255.0 |
| PC3 | 20 | 192.168.20.11 | 255.255.255.0 |
| PC4 | 30 | 192.168.30.11 | 255.255.255.0 |

No default gateways were configured because this lab focuses on Layer 2 switching.

---

## 6. Switching Implementation

### VLAN Configuration

Created VLANs 10, 20 and 30 on all three switches.

Access ports were assigned to their corresponding VLANs.

### Trunk Configuration

Configured IEEE 802.1Q trunk links between the switches.

Allowed VLANs:
- VLAN 10
- VLAN 20
- VLAN 30

Verification commands:

```cisco
show vlan brief
show interfaces trunk
```

### Spanning Tree Configuration

Enabled Rapid PVST+ and configured S1-CORE as the primary Root Bridge.

```cisco
spanning-tree mode rapid-pvst
spanning-tree
