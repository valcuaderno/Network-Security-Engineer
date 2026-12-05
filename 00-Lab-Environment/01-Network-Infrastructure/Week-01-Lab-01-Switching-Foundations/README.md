# Week 1 — Lab 1: Switching Foundations

## STP Redundancy Experiment

### Objective
Prevent Layer 2 switching loops using Rapid-PVST+.

### Topology
- S1-CORE: Root Bridge
- S2-ACCESS-A: Access Switch
- S3-ACCESS-B: Access Switch
- Redundant trunk connection between S2 and S3

### VLANs
| VLAN | Name |
|---|---|
| 10 | USERS |
| 20 | SERVERS |
| 30 | MANAGEMENT |

### Root Bridge
S1-CORE

### STP Verification Results

**S2-ACCESS-A**
- E0/0: Root Forwarding
- E0/1: Designated Forwarding
- E0/3: Designated Forwarding

**S3-ACCESS-B**
- E0/0: Root Forwarding
- E0/1: Designated Forwarding
- E0/3: Alternate Blocking

### Conclusion
STP detected the redundant Layer 2 path between S2 and S3 and placed S3 E0/3 into an alternate blocking state to prevent switching loops.

### Verification Commands
```cisco
show spanning-tree vlan 10
show interfaces trunk
show vlan brief
```

### Evidence
Screenshots of:
- EVE-NG network topology
- S2 spanning-tree output
- S3 spanning-tree output

### Status
STP redundancy experiment completed.

### Lessons Learned
- STP elects a root bridge.
- Non-root switches select root ports.
- Designated ports forward traffic.
- Alternate ports provide backup paths.
- STP prevents Layer 2 switching loops.
