# Day 3 — Isolated domain lab topology

**December 24, 2026 | Operation Service Desk**

```mermaid
flowchart TD
    HOST["Windows desktop host / Oracle VirtualBox"]
    HOST --> DC["OSD-DC01 | Windows Server 2025<br/>10.10.10.10/24 | AD DS + DNS"]
    HOST --> WS["OSD-WS01 | Windows 11<br/>10.10.10.20/24 | Domain member"]
    DC --- NET["OSD-LAB internal network<br/>10.10.10.0/24 | No default gateway"]
    WS --- NET
    DC -. "DNS / domain discovery / authentication" .-> WS
```

The Windows 11 workstation uses the domain controller as its DNS server. The workstation successfully resolved the DC name, received four ICMP replies with zero loss, discovered the domain and joined osd.test. The workstation authenticated as a fictional domain user. The network design does not bridge the laboratory to the household LAN; physical laptops and the Android phone are not shown as domain members. NAT was temporarily used during workstation setup, not as the intended steady-state lab network.

The next session should confirm the final adapter attachment on both guests, the OU and GPO scope, and effective endpoint policy. No external domain exposure or SIEM integration is claimed.
