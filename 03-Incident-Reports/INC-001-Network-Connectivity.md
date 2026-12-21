# INC-001 - Network Connectivity Failure

## Incident Details

- Analyst: Ali Radhi
- Date: December 21, 2026
- Category: Network Connectivity
- Environment: Personal Home Lab
- Priority: Low (Lab Environment)
- Status: Investigation Complete

## Incident Summary

A Windows desktop was unable to successfully
ping a Windows laptop connected to the same
local area network.

## Investigation Objectives

- Identify the cause of the connectivity failure.
- Verify local network configuration.
- Investigate endpoint security restrictions.
- Validate findings through controlled testing.

## Investigation Process

### 1. Network Configuration

Used ipconfig /all to identify:

- IPv4 addresses
- Subnet masks
- Default gateways
- DHCP configuration
- Network adapters

Confirmed that both endpoints were on the
same IPv4 subnet.

### 2. Connectivity Testing

Used ping to test communication between
the desktop, laptop, and default gateway.

Gateway connectivity was successful.
Endpoint-to-endpoint ICMP testing failed.

### 3. ARP Analysis

Used arp -a to examine cached IP-to-MAC
address mappings.

The destination endpoint appeared in the
ARP table, supporting successful local
address resolution.

### 4. Firewall Investigation

Examined Windows Defender Firewall settings.

Identified that the laptop was using the
Public firewall profile and that inbound
ICMP echo requests were restricted.

### 5. Controlled Remediation Test

Created a temporary inbound firewall rule
using netsh advfirewall.

The rule was restricted to:

- Inbound traffic
- ICMPv4 echo requests
- Specific source and destination IP addresses
- Public and Private firewall profiles

### 6. Verification

Repeated the connectivity test from the
desktop to the laptop.

The ping test succeeded after the temporary
firewall rule was applied.

### 7. Configuration Rollback

Removed the temporary firewall rule and
repeated the connectivity test.

The ping test failed again, confirming
the effect of the firewall configuration.

## Root Cause

Windows Defender Firewall was blocking
inbound ICMP echo requests on the laptop.

## Final Outcome

The root cause was successfully identified
and verified through controlled testing.

The original firewall configuration was
restored to maintain the existing security
posture.

No permanent firewall exceptions were left
in place.

## Tools and Commands

| Command | Purpose |
|---|---|
| ipconfig /all | Network configuration |
| ping | ICMP connectivity testing |
| arp -a | IP-to-MAC address mapping |
| netsh advfirewall | Firewall management |

## Lessons Learned

- Successful gateway connectivity does not
  guarantee endpoint-to-endpoint connectivity.
- ARP analysis helps isolate local network issues.
- Failed ping tests do not necessarily mean
  that an endpoint is offline.
- Firewall restrictions can affect diagnostic
  traffic.
- Configuration changes should be controlled,
  verified, and documented.

## Security and Privacy

This investigation was conducted on authorized
personal equipment in a home lab environment.

Private network identifiers have been omitted
from public documentation.
