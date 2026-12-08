# Week 2 – Routing and Multi-Site Connectivity

## Lab Overview

**Objective:** Connect HQ and two branch networks using static routing and single-area OSPF.

**Tool:** Cisco Packet Tracer

## Network Topology

Three routers were configured:

- R1-HQ
- R2-BRANCH1
- R3-BRANCH2

A shared Ethernet WAN transit network connects all three routers.

## IP Addressing Plan

| Device | Interface | IP Address |
|---|---|---|
| R1-HQ | G0/0/0 | 192.168.10.1/24 |
| R1-HQ | G0/0/1 | 10.0.12.1/29 |
| R2-BRANCH1 | G0/0/0 | 192.168.20.1/24 |
| R2-BRANCH1 | G0/0/1 | 10.0.12.2/29 |
| R3-BRANCH2 | G0/0/0 | 192.168.30.1/24 |
| R3-BRANCH2 | G0/0/1 | 10.0.12.3/29 |

## OSPF Configuration

- Routing protocol: OSPF
- Process ID: 1
- Area: 0
- R1 Router ID: 1.1.1.1
- R2 Router ID: 2.2.2.2
- R3 Router ID: 3.3.3.3

## Practical Exercises

1. Configured IP addressing on all routers.
2. Configured and verified static routes.
3. Replaced static routing with single-area OSPF.
4. Verified OSPF neighbor relationships.
5. Verified dynamically learned OSPF routes.
6. Simulated WAN interface failure and recovery.
7. Removed an OSPF network statement to simulate a routing advertisement fault.
8. Restored the configuration and verified route recovery.
9. Tested PC-to-PC connectivity across all three LANs.

## Verification Commands

```cisco
show ip ospf neighbor
show ip route ospf
show ip protocols
show ip ospf database
show ip interface brief
```

## Lab Results

- OSPF neighbors successfully reached FULL state.
- Remote LAN networks were learned through OSPF.
- WAN failure and recovery were tested.
- OSPF advertisement fault was introduced and corrected.
- End-to-end PC connectivity was verified.

## Skills Practiced

- IPv4 addressing and subnetting
- Static routing
- OSPF single-area configuration
- OSPF neighbor troubleshooting
- Dynamic route learning
- Routing failure and recovery
- Network troubleshooting

## Conclusion

This lab provided practical experience configuring and troubleshooting a multi-site routed network using Cisco Packet Tracer and OSPF.

All activities were performed in a personal home lab environment.
