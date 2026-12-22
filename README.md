# Operation Service Desk

## Project Overview

Operation Service Desk is a hands-on IT support and system administration home lab designed to develop practical troubleshooting, networking, endpoint security, and enterprise IT administration skills.

**Author:** Ali Radhi
**Start Date:** December 21, 2026
**Status:** In Progress
**Environment:** Home Lab

## Project Objectives

- Develop practical IT Help Desk skills.
- Diagnose and resolve network connectivity issues.
- Understand Windows endpoint security.
- Practice structured incident management.
- Build Windows Server and Active Directory skills.
- Document technical investigations and resolutions.

## Lab Environment

- Windows desktop
- Windows laptop
- Mobile endpoint
- Residential router
- Windows Defender Firewall
- Windows Command Prompt
- Local area network (LAN)

## Day 1 - Network Discovery and Troubleshooting

### Completed Tasks

- [x] Hardware asset discovery
- [x] Network configuration analysis
- [x] Network topology mapping
- [x] IPv4 and subnet mask identification
- [x] Default gateway verification
- [x] ARP table analysis
- [x] Windows Firewall investigation
- [x] Controlled firewall rule testing
- [x] Firewall configuration rollback
- [x] DNS resolution testing
- [x] External IPv4 connectivity testing

## Incident Report: INC-001

### Issue

Two Windows endpoints were unable to communicate using ICMP echo requests.

### Investigation

1. Verified endpoint IP configurations.
2. Confirmed default gateway connectivity.
3. Examined ARP table entries.
4. Investigated Windows Firewall settings.
5. Created a restricted inbound ICMP rule.
6. Verified successful communication.
7. Removed the temporary firewall rule.

### Root Cause

Windows Firewall was blocking inbound ICMP echo requests.

### Outcome

Connectivity was successfully verified during controlled testing. The original firewall configuration was restored after validation.

## Technical Commands Utilized

| Command | Purpose |
|---|---|
| ipconfig | Display network configuration |
| ipconfig /all | Detailed network information |
| ping | Test ICMP connectivity |
| arp -a | Inspect IP-to-MAC mappings |
| nslookup | Test DNS resolution |
| netsh advfirewall | Manage Windows Firewall |

## Day 2 — Windows Server, Active Directory, IAM & SOC audit

**December 22, 2026 | Home lab**

- Deployed Windows Server 2025 Standard Evaluation in VirtualBox and configured a static IPv4 address.
- Built the isolated osd.test Active Directory forest with DNS, a writable global catalog domain controller, and verified selected DCDiag tests, LDAP DNS records, SYSVOL and NETLOGON.
- Created eight custom OUs (one parent, seven children), five fictional employees and five department security groups. Confirmed all five group memberships with PowerShell.
- Investigated an existing Defender update failure on the Windows host and verified that newer intelligence signatures were present; no manual remediation was required.
- Simulated an HR employee password reset, diagnosed password policy rejection, then successfully reset the password without weakening the policy.
- Correlated the password reset with Security Event ID 4724 (Audit Success), identifying the administrator and target account.

### Deliverables
- [AD deployment and validation](04-Active-Directory/Day-2-Active-Directory-Deployment.md)
- [Defender update incident](03-Incident-Reports/INC-002-Defender-Update-Failure.md)
- [HD-001: Password reset](05-Help-Desk-Tickets/HD-001-Password-Reset.md)
- [SOC-001: Password reset audit](06-SOC-Investigations/SOC-001-Password-Reset-Audit.md)
- [Network topology](07-Architecture/Day-2-Network-Topology.md)
- [AD, IAM and SOC screen-photo evidence](08-Evidence-Screenshots/Day-2-AD-IAM-SOC-Evidence.pdf)
- [Defender evidence](08-Evidence-Screenshots/INC-002-Redacted-Evidence.pdf)

### Baseline snapshot
The lab operator confirmed that the VM baseline snapshot was taken after the session.

### Next milestones
Verify internal-network settings, add a domain-capable Windows client, validate employee sign-in, review audit configuration and account creation, strengthen password and lockout policies, test resource access and connect security telemetry to the SIEM. The password reset was verified; full client sign-in, permissions tests and 4720 investigation are pending. DNS queries succeeded but an initial timeout and reverse server-name issue remain uninvestigated.

All company users are fictional and activity occurred in an authorized home lab. Screenshots are original screen photos cropped and redacted for privacy.

## Project Roadmap

- [x] Network discovery
- [x] Local connectivity troubleshooting
- [x] Firewall investigation
- [x] DNS resolution testing
- [ ] Additional network diagnostics
- [x] Windows Server installation
- [x] Active Directory configuration
- [x] Organizational unit management
- [x] User and group administration
- [ ] Group Policy configuration
- [x] Initial help desk ticket simulation (password reset)
- [x] SOC audit investigation (Event 4724)
- [x] Domain controller baseline snapshot
- [ ] Domain client join and employee sign-in
- [ ] Additional help desk ticket simulations and security event investigations
- [ ] Final technical documentation

## Skills Demonstrated

- Network troubleshooting
- TCP/IP fundamentals
- DNS and DHCP fundamentals
- Windows endpoint troubleshooting
- Firewall configuration
- Root cause analysis
- Incident investigation
- Technical documentation
- Security configuration management
- Windows Server 2025 and Active Directory administration
- Identity and access management
- PowerShell verification
- Password reset troubleshooting
- Windows Security audit event analysis

## Disclaimer

This project is conducted in a personal home lab for educational and professional development purposes.

Sensitive network information is excluded from public documentation.

## Author

Ali Radhi

Aspiring IT Support and Cybersecurity Professional

GitHub: https://github.com/AliRadhi-Cyber
