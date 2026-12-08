# Week 2 – Routing and Multi-Site Connectivity

**Project:** Enterprise HQ and Branch Routing  
**Platform:** Cisco Packet Tracer  
**Routing Protocol:** OSPFv2  
**OSPF Area:** Area 0  
**Lab Type:** Personal Network Engineering Lab

---

## 1. Project Overview

Designed and configured a simulated enterprise network connecting one headquarters and two branch offices.

The lab demonstrates static routing, dynamic routing using OSPF, neighbor adjacency verification, route failure testing, recovery, and troubleshooting.

## 2. Network Topology

![OSPF Network Topology](ospf%20topology.png)

### Network Devices

| Device | Role | Router ID |
|---|---|---|
| R1-HQ | Headquarters | 1.1.1.1 |
| R2-BRANCH1 | Branch 1 | 2.2.2.2 |
| R3-BRANCH2 | Branch 2 | 3.3.3.3 |

## 3. IP Addressing Plan

| Device | Interface | IP Address |
|---|---|---|
| R1-HQ | G0/0/0 | 192.168.10.1/24 |
| R1-HQ | G0/0/1 | 10.0.12.1/29 |
| R2-BRANCH1 | G0/0/0 | 192.168.20.1/24 |
| R2-BRANCH1 | G0/0/1 | 10.0.12.2/29 |
| R3-BRANCH2 | G0/0/0 | 192.168.30.1/24 |
| R3-BRANCH2 | G0/0/1 | 10.0.12.3/29 |

## 4. OSPF Configuration

- Process ID: 1
- Area: 0
- R1 Router ID: 1.1.1.1
- R2 Router ID: 2.2.2.2
- R3 Router ID: 3.3.3.3
- LAN interfaces configured as passive interfaces

## 5. Technical Implementation

The following activities were performed:

1. Built a three-router enterprise topology.
2. Configured LAN and WAN interface addressing.
3. Implemented static routing.
4. Replaced static routes with single-area OSPF.
5. Verified OSPF neighbor relationships and learned routes.
6. Simulated WAN interface failure.
7. Observed OSPF adjacency loss and route withdrawal.
8. Restored WAN connectivity.
9. Removed an OSPF network statement to simulate an advertisement fault.
10. Restored the configuration and verified route recovery.

## 6. Verification Commands

```cisco
show ip ospf neighbor
show ip route ospf
show ip protocols
show ip ospf database
show ip interface brief
```

## 7. Test Results

| Test | Expected Result | Lab Result |
|---|---|---|
| OSPF neighbor formation | FULL adjacency | Successful |
| OSPF route learning | Remote LAN routes learned | Successful |
| WAN failure | Neighbor and route withdrawal | Tested |
| WAN recovery | Neighbor and route restored | Tested |
| OSPF network statement fault | Remote LAN advertisement removed | Tested |
| PC-to-PC connectivity | End-to-end communication | Successful |

## 8. Troubleshooting Evidence

### WAN Failure

![WAN Failure](during%20failure.png)

### WAN Recovery

![WAN Recovery](after%20failure.png)

## 9. Skills Demonstrated

- IPv4 addressing and subnetting
- Static and dynamic routing
- OSPFv2 configuration
- OSPF neighbor troubleshooting
- Routing table analysis
- Network failure detection
- Route withdrawal and recovery
- End-to-end connectivity testing

## 10. Conclusion

This project provided hands-on experience designing, configuring, testing, and troubleshooting a simulated multi-site enterprise network.

All configurations and tests were performed in a personal Cisco Packet Tracer lab environment.
