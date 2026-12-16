# Week 6 – FortiGate NAT and Service Publishing

## Overview
This lab demonstrates outbound Source NAT (SNAT), inbound Destination NAT (DNAT), and secure publication of an internal Apache web server using FortiGate.

## Lab Environment
- Firewall: FortiGate
- Network Simulator: EVE-NG
- External Client: VPCS-EXT
- Internal Client: PC1 / TinyLinux
- Web Server: Kali Linux Apache
- ISP Router: R1-ISP

## Network Addressing

| Device | Interface | IP Address |
|---|---|---|
| FortiGate | port1 (WAN) | 203.0.113.2/30 |
| FortiGate | port2 (LAN) | 192.168.85.134/24 |
| FortiGate | port3 (DMZ) | 192.168.20.1/24 |
| R1-ISP | Ethernet0/0 | 203.0.113.1/30 |
| R1-ISP | Ethernet0/1 | 198.51.100.1/24 |
| PC1 | LAN | 192.168.85.11/24 |
| Kali Linux | DMZ | 192.168.20.10/24 |
| VPCS-EXT | External | 198.51.100.10/24 |

## Lab 1 – Outbound SNAT

Configured policy-based NAT on the LAN-to-WAN firewall policy.

- Original source: 192.168.85.11
- Translated source: 203.0.113.2
- Destination: 198.51.100.10

Verified using the FortiGate session table.

## Lab 2 – Inbound DNAT / VIP

Created Virtual IP object:

- Name: VIP_KALI_WEB
- External IP: 203.0.113.2
- External Port: 8080
- Internal IP: 192.168.20.10
- Internal Port: 80
- Protocol: TCP

## Lab 3 – Inbound Firewall Policy

Policy: WAN_TO_KALI_WEB

- Incoming interface: port1
- Outgoing interface: port3
- Source: 198.51.100.10/32
- Destination: VIP_KALI_WEB
- Service: HTTP
- Action: ACCEPT

Only the authorized external test client was permitted.

## Lab 4 – Security Validation

- Verified authorized external HTTP access.
- Temporarily changed the permitted source address to simulate an unauthorized client.
- Confirmed that the unauthorized client could not access the published service.
- Restored the original source address.
- Enabled and verified allowed traffic logging.

## Key Learning Outcomes

- Understand the difference between SNAT and DNAT.
- Configure FortiGate Virtual IP port forwarding.
- Apply least-privilege firewall policies.
- Restrict external access by source IP.
- Verify NAT translations using session diagnostics.
- Review firewall traffic logs.

## Security Considerations

A Virtual IP does not independently authorize traffic. A matching firewall policy is required. Publishing an internal service should use restricted source addresses, specific destination services, and traffic logging.

## Lab Status
Week 6 Knowledge Assessment: PASSED – 5/5 (100%).

## Network Topology

![Week 6 FortiGate NAT Lab Network](./Week%206%20FortiGate%20NAT%20Lab%20Network.png)

## VIP Configuration

![FortiGate VIP Configuration](./VIP.png)

