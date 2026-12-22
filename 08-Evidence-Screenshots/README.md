# Day 1 — Evidence Index

**Project:** Operation Service Desk  
**Author:** Ali Radhi  
**Lab date:** December 21, 2026  
**Environment:** Authorized personal home lab

These are cropped, privacy-redacted copies of photographs captured during the actual lab. Opaque masks cover network identifiers, account names and other private details. The visible diagnostic output has not been reconstructed or altered. Original photos are retained privately.

| Evidence | Observation |
|---|---|
| [01-IP-Configuration.png](01-IP-Configuration.png) | IPv4 subnet mask, DNS/DHCP fields, and separate VirtualBox host-only adapter. |
| [02-Gateway-Connectivity.png](02-Gateway-Connectivity.png) | Default gateway replied to all four ICMP requests; 0% packet loss. |
| [03-Endpoint-Ping-Failure.png](03-Endpoint-Ping-Failure.png) | Desktop-to-laptop ping timed out; 100% packet loss. |
| [04-ARP-Analysis.png](04-ARP-Analysis.png) | Dynamic ARP entries were present; private mappings and user/account identifiers are masked. |
| [05-Firewall-Rule-Disabled.png](05-Firewall-Rule-Disabled.png) | Inbound ICMPv4 echo-request allow rule was disabled. |
| [06-Temporary-Rule-Created.png](06-Temporary-Rule-Created.png) | Administrator Command Prompt accepted a temporary ICMPv4 allow rule (`Ok.`). The address and profile arguments are outside the cropped region. |
| [07-DNS-Resolution.png](07-DNS-Resolution.png) | Successful DNS lookup for google.com returned IPv4 and IPv6 addresses; resolver details are masked. |

## Follow-up observations

The successful desktop-to-laptop retest after the temporary rule was created, the failed retest following rollback, and the successful external IP ping were reported by the lab operator during the session; no corresponding standalone photographs were provided for these tests.

The investigation supports Windows Firewall filtering of inbound ICMP on the laptop. The temporary rule was removed to restore the baseline. This was a diagnostic exercise, not a permanent firewall exception or a demonstration of all forms of endpoint connectivity.

## Related documentation

- [Network Discovery Report](../01-Network-Discovery/Network-Discovery-Report.md)
- [Command Reference](../02-Network-Troubleshooting/Command-Reference.md)
- [INC-001 — Network Connectivity](../03-Incident-Reports/INC-001-Network-Connectivity.md)
