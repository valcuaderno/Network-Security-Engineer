# Week 5 – FortiGate Firewall Fundamentals

## Objective
Build and configure a segmented network using FortiGate with WAN, LAN, and DMZ interfaces.

## Lab Environment
- FortiGate VM
- EVE-NG
- VPCS
- Kali Linux Web Server

## Network Addressing

| Network | Address |
|---|---|
| LAN | 192.168.85.0/24 |
| FortiGate LAN | 192.168.85.134 |
| DMZ | 192.168.20.0/24 |
| Kali Web Server | 192.168.20.10 |
| WAN | 203.0.113.0/30 |
| FortiGate WAN | 203.0.113.2 |

## Firewall Policies

1. LAN-to-DMZ-WEB: Allow HTTP from LAN to Kali.
2. LAN-to-WAN: Allow outbound traffic with NAT enabled.
3. No broad WAN-to-LAN allow policy.

## Verification Results
- LAN-to-DMZ HTTP access: Successful.
- LAN-to-WAN connectivity: Successful.
- WAN-to-LAN test: Timed out as expected.
- Firewall policy audit: Verified.
- Controlled policy failure and recovery: Successful.
- Deny logging: Not yet verified.

## Lessons Learned
- Firewall policy matching.
- Source NAT and PAT fundamentals.
- Implicit deny.
- Network segmentation.
- Troubleshooting routing and firewall policies.
- Configuration backup and recovery.

## Lab Status
Completed – Practical assessment and knowledge assessment passed.

Note: This is a simulated home lab, not a production deployment.
## Network Topology

![Week 5 FortiGate Enterprise Lab Topology](./Week%205%20FortiGate%20Enterprise%20Lab%20Topology.png)
