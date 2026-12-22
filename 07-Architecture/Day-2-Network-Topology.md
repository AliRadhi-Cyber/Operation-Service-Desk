# Day 2 — Network architecture

The topology distinguishes configured lab systems from proposed future systems. The physical desktop and its VM are not the same computer. The existing SOC VM is separate. No routing from the internal OSD network to the household network is intended.

```mermaid
flowchart TD
    R["Household router / LAN"] --- D["Windows desktop host<br/>VirtualBox"]
    R --- H["HP Windows laptop"]
    R --- P["Android phone"]
    D --> SOC["Existing SOC VM<br/>Separate; unchanged in Day 2"]
    D --> DC["OSD-DC01<br/>Windows Server 2025<br/>10.10.10.10/24<br/>AD DS + DNS | osd.test"]
    DC --- N["OSD-LAB internal network<br/>10.10.10.0/24<br/>No gateway intended"]
    N -.-> WS["PLANNED: OSD-WS01<br/>Windows domain-capable client<br/>10.10.10.20/24<br/>DNS 10.10.10.10"]
```

The final attachment of each VM to the intended internal network should be verified in VirtualBox before workstation onboarding. Dotted connection = proposed, not operational. Household device roles and direct connectivity were explored on Day 1; this architecture does not claim the physical Windows Home computers are domain joined.
