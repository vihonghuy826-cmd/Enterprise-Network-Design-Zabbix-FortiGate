# Enterprise Network Design & Performance Monitoring with FortiGate and Zabbix

**Project type:** Academic team project  
**Course:** Network Design and Performance  
**Institution:** Posts and Telecommunications Institute of Technology (PTIT)  
**Simulation platform:** EVE-NG

## Overview
Designed and simulated a network for a three-floor supermarket. The proposed infrastructure supports POS terminals, office users, internal servers, IP cameras, staff Wi-Fi, guest Wi-Fi, and warehouse devices.

The topology follows a **Core – Distribution – Access** architecture. EVE-NG was used to build the virtual lab, validate connectivity and routing, test Internet access, and evaluate network behavior with Zabbix.

## Network Topology
![Supermarket network topology](assets/network-topology.webp)

*The diagram above is the project network model supplied for this repository. It shows the Core, Distribution, and Access layers, FortiGate firewall, Zabbix monitoring server, and endpoint VLAN segments.*

## VLAN and IP Addressing Plan

| VLAN | Name | Purpose | Subnet | Default gateway |
|---:|---|---|---|---|
| 10 | POS | Payment terminals | `10.10.10.0/24` | `10.10.10.1` |
| 20 | OFFICE | Office users | `10.10.20.0/24` | `10.10.20.1` |
| 30 | SERVER | Internal servers | `10.10.30.0/24` | `10.10.30.1` |
| 40 | CCTV | IP cameras | `10.10.40.0/24` | `10.10.40.1` |
| 50 | STAFF | Staff wireless | `10.10.50.0/24` | `10.10.50.1` |
| 60 | GUEST | Guest wireless | `10.10.60.0/24` | `10.10.60.1` |
| 70 | WAREHOUSE | Warehouse devices | `10.10.70.0/24` | `10.10.70.1` |
| 99 | MGMT | Network management | `10.10.99.0/24` | `10.10.99.1` |

## Technologies
- **Network emulation:** EVE-NG
- **Firewall:** Fortinet FortiGate
- **Monitoring:** Zabbix
- **Monitoring protocol:** SNMP
- **Network features:** VLAN, 802.1Q trunking, inter-VLAN routing, STP, ICMP, static routing, NAT

## Implementation Summary

### 1. Virtual network lab
Built an EVE-NG topology with FortiGate, Layer 3 Core Switches, Layer 2 Distribution and Access Switches, an ISP-side connection, and endpoint devices representing the VLANs.

### 2. VLANs and routing
Designed eight functional VLANs, assigned IP subnets, configured access/trunk links, and enabled inter-VLAN routing on the Core Switches.

### 3. Redundancy
Designed dual Core Switches and redundant uplinks. STP was used to prevent Layer 2 loops and support recovery through alternate links during the tested uplink-failure scenario.

### 4. FortiGate Internet edge
Integrated FortiGate for WAN connectivity. The lab configuration included a default route, routes back to internal VLAN networks, an IPv4 firewall policy, and NAT for outbound Internet access.

### 5. Zabbix monitoring
Deployed Zabbix in the EVE-NG environment and used SNMP to collect monitoring data from the Core Switches. Monitored items included:
- ICMP Ping, ICMP Loss, and ICMP Response Time
- Interface Traffic
- Bits Received and Bits Sent
- Interface Operational Status

Zabbix graphs were used to observe traffic changes during inter-VLAN test scenarios.

## Validation and Results
The report documents tests for:
- Inter-VLAN connectivity, including Staff-to-Server communication
- POS-to-Server and Server-to-Staff reachability
- Staff-to-Camera reachability
- Internet access from internal VLANs through FortiGate
- Zabbix traffic monitoring on Core Switch uplinks
- Uplink failure simulation by shutting down a Core uplink and observing STP convergence and traffic recovery through an alternate path

Documented test observations include successful ICMP connectivity, 0% packet loss in the reported POS/Server and Server/Staff tests, and response times of approximately 1–5 ms. Zabbix graphs showed traffic changes on Core-to-Distribution links during generated test traffic.

**All results above are from the EVE-NG simulation, not a production deployment.**

## Limitations and Future Improvements
The report identifies the following limitations:
- The system was simulated, not deployed on physical production equipment.
- QoS was not implemented.
- Firewall redundancy and Core load balancing were not implemented.
- Monitoring focused on SNMP and ICMP; Syslog and NetFlow were not included.
- Detailed ACL policies between all VLANs were not fully implemented.

Future work could include more detailed inter-VLAN security policies, Syslog/NetFlow visibility, QoS, and a tested firewall high-availability design.

## My Contribution
Update this section to accurately describe the parts you personally handled. Separate your own work from tasks completed by other team members.

## Disclaimer
This is an academic team project and virtual lab simulation. Do not publish unredacted student IDs, personal contact details, credentials, private keys, VPN profiles, or confidential configurations.
