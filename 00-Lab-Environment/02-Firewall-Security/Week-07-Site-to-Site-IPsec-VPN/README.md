# Week 7 – FortiGate Site-to-Site IPsec VPN

## 1. Lab Overview

This lab demonstrates a route-based Site-to-Site IPsec VPN connecting two remote office networks through an ISP router.

**Objectives**
- Configure IPsec Phase 1 and Phase 2.
- Establish an encrypted VPN tunnel between HQ and Branch.
- Configure routing and firewall policies for VPN traffic.
- Verify bidirectional communication between LAN hosts.
- Troubleshoot VPN routing and Reverse Path Forwarding (RPF) failures.
- Document the root cause and remediation.

## 2. Lab Environment

- EVE-NG
- FortiGate-VM at HQ
- FortiGate-VM at Branch
- ISP Router
- HQ Linux Host
- Branch Linux Host

## 3. Network Topology

HQ LAN → FGT-HQ → ISP Router → FGT-Branch → Branch LAN

The ISP router connects both FortiGate WAN interfaces and provides routing between their WAN networks.

## 4. IP Addressing

| Device | Interface | IP Address | Purpose |
|---|---|---|---|
| FGT-HQ | port1 | 203.0.113.2/30 | HQ WAN |
| ISP Router | e0/0 | 203.0.113.1/30 | HQ WAN Gateway |
| FGT-Branch | port1 | 198.51.100.2/30 | Branch WAN |
| ISP Router | e0/1 | 198.51.100.1/30 | Branch WAN Gateway |
| FGT-HQ | port3 | 192.168.10.1/24 | HQ LAN Gateway |
| HQ Linux | NIC | 192.168.10.10/24 | HQ LAN Host |
| FGT-Branch | port2 | 192.168.30.1/24 | Branch LAN Gateway |
| Branch Linux | NIC | 192.168.30.10/24 | Branch LAN Host |

## 5. ISP Router Static Routes

```cisco
ip route 192.168.10.0 255.255.255.0 203.0.113.2
ip route 192.168.30.0 255.255.255.0 198.51.100.2
```

These routes allow the ISP router to reach the two LAN networks through their respective FortiGate WAN interfaces.

## 6. IPsec VPN Configuration

### Phase 1

| Parameter | Configuration |
|---|---|
| HQ Tunnel | HQ-TO-BRANCH |
| Branch Tunnel | BRANCH-TO-HQ |
| IKE Version | IKEv2 |
| Authentication | Pre-shared Key |
| Encryption | DES (lab VM limitation) |
| Authentication Algorithm | SHA256 |
| DH Group | 14 |
| Lifetime | 86400 seconds |

*DES is used only to accommodate the available lab VM. It is not recommended for production VPN deployments.*

### Phase 2

| Parameter | HQ | Branch |
|---|---|---|
| Local Subnet | 192.168.10.0/24 | 192.168.30.0/24 |
| Remote Subnet | 192.168.30.0/24 | 192.168.10.0/24 |
| Encryption | DES | DES |
| Authentication | SHA256 | SHA256 |
| PFS | Enabled | Enabled |
| DH Group | 14 | 14 |

## 7. Firewall Policies

VPN policies were configured on both FortiGate devices to permit traffic between the HQ and Branch LANs.

- HQ LAN → HQ-TO-BRANCH
- HQ-TO-BRANCH → HQ LAN
- Branch LAN → BRANCH-TO-HQ
- BRANCH-TO-HQ → Branch LAN

VPN policies use ACCEPT action with NAT disabled.

Separate LAN-to-WAN policies provide internet access using NAT.

## 8. Routing

The FortiGate devices require:
- Default routes toward the ISP router.
- VPN routes toward the IPsec tunnel interfaces.
- Connected routes for local LAN and WAN networks.

### HQ VPN Route

Remote subnet: 192.168.30.0/24  
Outgoing interface: HQ-TO-BRANCH  
Distance: 10

### HQ Blackhole Route

The VPN wizard created a blackhole route for the remote network.

Initial distance: 1  
Corrected distance: 20

## 9. Troubleshooting

### Problem

Branch-to-HQ Linux traffic initially failed even though the IPsec tunnel and Phase 2 selector were UP.

FortiGate debug flow showed:

```text
reverse path check fail, drop
```

### Root Cause

The HQ FortiGate had a blackhole route with distance 1, while the VPN route had distance 10.

The blackhole route became the preferred route for the Branch LAN, causing the reverse path check to fail for incoming VPN traffic.

### Solution

Changed the HQ blackhole route distance from 1 to 20.

This allowed the VPN route with distance 10 to become the preferred route.

### Verification

Routing lookup for 192.168.30.10 confirmed:

- Blackhole route distance 20
- VPN route distance 10
- VPN route selected as the best route

## 10. Connectivity Validation

| Test | Result |
|---|---|
| HQ Linux → HQ Gateway | Successful |
| Branch Linux → Branch Gateway | Successful |
| Branch FortiGate → HQ WAN | Successful |
| Branch Linux → HQ Linux | Successful |
| HQ Linux → Branch Linux | Successful |
| IPsec Phase 2 Selector | 1/1 UP |
| VPN RX Errors | 0 |
| HQ VPN TX Errors | 2 historical errors |

Final IPsec counters showed increasing RX/TX packets during successful traffic testing. TX errors remained at 2 and did not increase during the latest validation.

## 11. Lessons Learned

- An UP IPsec tunnel does not guarantee end-to-end connectivity.
- Correct routing is essential for successful VPN traffic forwarding.
- Blackhole routes can interfere with VPN route selection.
- FortiGate RPF checks help prevent asymmetric or invalid traffic paths.
- Debug flow and routing-table inspection are essential troubleshooting tools.
- Bidirectional connectivity must be validated from both LANs.

## 12. Lab Status

**Week 7 – Site-to-Site IPsec VPN: Successfully Validated**

Bidirectional connectivity between HQ and Branch LAN hosts was established after correcting HQ route preference.

## 13. Screenshots

Add the following screenshots to this folder:

- Network topology
- HQ Phase 1 and Phase 2 configuration
- Branch Phase 1 and Phase 2 configuration
- VPN tunnel summary
- HQ routing-table lookup for Branch LAN
- RPF failure debug output
- Successful HQ-to-Branch ping
- Successful Branch-to-HQ ping
- Final VPN counters

## 14. Lab Evidence

### Network Topology
![Week 7 IPsec VPN FortiGate Lab](Week%207%20IPsec%20VPN%20FortiGate%20Lab.png)

### IPsec Tunnel Status
![VPN Status](vpn-status.png)

### Routing Fix
![Routing Fix](routing-fix.png)

### HQ to Branch Connectivity
![HQ to Branch Ping](hq-to-branch-ping.png)

### Branch to HQ Connectivity
![Branch to HQ Ping](branch-to-hq-ping.png)


