# STP Failover Experiment

## 1. Objective

Test network resilience by simulating a failure of the direct S1-to-S3 trunk link and observing how Rapid Spanning Tree Protocol (RSTP) responds.

## 2. Failure Simulation

On S1-CORE, Ethernet0/1 was disabled:

```cisco
configure terminal
interface Ethernet0/1
shutdown
end
```

This simulated a failure of the direct connection between S1-CORE and S3-ACCESS-B.

## 3. Observed Result

S3 selected Ethernet0/3 as its new Root Port, using the redundant connection through S2.

```text
Root ID Address: aabb.cc00.2000
Root Path Cost: 200
Root Port: Ethernet0/3
```

## 4. Interface State After Failure

| Interface | Role | State |
|---|---|---|
| Ethernet0/0 | Designated | Learning |
| Ethernet0/1 | Designated | Forwarding |
| Ethernet0/3 | Root | Forwarding |

**Note:** Learning was observed during the transition. Verify the final stable state separately.

## 5. Conclusion

Rapid Spanning Tree detected the failure of the direct S1-to-S3 link. S3 switched to the redundant S2-to-S3 path through Ethernet0/3 to maintain connectivity to the root bridge.

## 6. Lessons Learned

- STP provides Layer 2 path redundancy.
- An alternate port can become the Root Port after a link failure.
- RSTP supports faster reconvergence than traditional STP.
- Root path cost influences path selection.

## 7. Verification Evidence

Screenshots and command outputs are stored in the lab's screenshots folder.

## 8. Lab Environment

- Simulator: EVE-NG
- Switches: Cisco IOL Layer 2
- Protocol: Rapid PVST+
- Project: Network Security Engineer Home Lab

  ## 9. Screenshots

### Before Failure
![STP Before Failure](../screenshots/01-stp-before-failure.png)

### During Failure
![STP During Failure](../screenshots/02-stp-during-failure.png)

### After Restoration
![STP After Restoration](../screenshots/03-stp-after-restoration.png)

### Root Bridge Verification
![STP Root Bridge](../screenshots/04-stp-root-bridge.png)
