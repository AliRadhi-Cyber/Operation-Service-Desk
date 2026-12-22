# Network Discovery Report

## Project Information

- Project: Operation Service Desk
- Analyst: Ali Radhi
- Date: December 21, 2026
- Environment: Personal Home Lab
- Status: Completed

## Objective

Identify network assets, examine endpoint
configurations, understand network topology,
and establish a baseline for troubleshooting.

## Network Asset Inventory

| Device | Function |
|---|---|
| Windows Desktop | Primary workstation |
| Windows Laptop | Secondary workstation |
| Mobile Device | Wireless endpoint |
| Residential Router | Default gateway |
| VirtualBox Adapter | Virtual networking |

## Network Topology

Internet
    |
Residential Router
    |
Local Area Network
    |
    +-- Windows Desktop
    +-- Windows Laptop
    +-- Mobile Device

## Network Configuration

| Component | Configuration |
|---|---|
| Network Type | Local Area Network |
| IPv4 Addressing | Private IPv4 |
| Subnet Mask | 255.255.255.0 |
| CIDR Prefix | /24 |
| Default Gateway | Residential router |
| DHCP | Automatic addressing |
| DNS | Configured network resolver |

Actual endpoint addresses and MAC addresses
have been omitted for privacy.

## Network Discovery Process

### 1. Endpoint Identification

Identified physical devices connected
to the local network.

### 2. IP Configuration Analysis

Executed ipconfig /all to examine:

- IPv4 addresses
- Subnet masks
- Default gateways
- DHCP configuration
- DNS servers
- Physical MAC addresses
- Network adapter information

### 3. Network Adapter Identification

Distinguished physical network adapters
from VirtualBox virtual network adapters.

Identified the active network interface
used for local network communication.

### 4. Local Connectivity Testing

Used ping to verify communication with
the default gateway.

Successfully confirmed gateway connectivity.

### 5. ARP Table Analysis

Executed arp -a to examine cached
IP-to-MAC address mappings.

Identified an entry associated with
another endpoint on the local network.

### 6. DNS Resolution Testing

Executed nslookup google.com.

Successfully verified domain name resolution.

### 7. External Connectivity Testing

Executed ping 8.8.8.8.

Successfully verified external IPv4
ICMP connectivity.

## Test Results

| Test | Result |
|---|---|
| Network asset identification | Passed |
| IPv4 configuration analysis | Passed |
| Default gateway connectivity | Passed |
| ARP table analysis | Passed |
| DNS resolution | Passed |
| External IPv4 connectivity | Passed |
| Domain-based ping | Pending verification |

## Key Findings

- Physical endpoints shared the same IPv4 subnet.
- The residential router served as the default gateway.
- Virtual network adapters were separate from
  the primary network interface.
- DNS resolution was functioning correctly.
- External IPv4 connectivity was confirmed.
- Endpoint firewall restrictions affected
  local ICMP connectivity.

## Technical Skills Demonstrated

- Network asset discovery
- IPv4 addressing
- Subnet identification
- Network topology mapping
- DHCP and DNS fundamentals
- ARP analysis
- Network adapter identification
- Connectivity troubleshooting

## Conclusion

Successfully established a network baseline
and identified the primary components of
the home lab environment.

The findings supported the investigation
documented in incident report INC-001.

## Related Documentation

[INC-001 Incident Report](../03-Incident-Reports/INC-001-Network-Connectivity.md)

## Security and Privacy

This project was conducted on authorized
personal equipment for educational purposes.

Sensitive network identifiers have been
excluded from public documentation.
