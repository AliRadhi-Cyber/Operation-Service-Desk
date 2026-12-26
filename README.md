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
- Built the isolated lab domain Active Directory forest with DNS, a writable global catalog domain controller, and verified selected DCDiag tests, LDAP DNS records, SYSVOL and NETLOGON.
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

## Day 3 — Windows 11 domain join, service desk recovery & endpoint access policy

**December 24, 2026 | Home lab**

- Built the domain workstation in VirtualBox, configured UEFI, Secure Boot, TPM 2.0, static IPv4 and domain DNS.
- Validated connectivity and Active Directory domain discovery, then joined the workstation to lab domain.
- Resolved a simulated forgotten-password ticket for James Carter; verified the user's successful password change, workstation sign-in and IT Support group membership.
- Correlated Security Event 4724 (administrator password reset) with Event 4723 (user password change) from the domain controller.
- Created the workstation access-policy GPO and configured the sign-in notice, 10-minute inactivity limit, secure UAC credential prompt and logon auditing.

### Day 3 deliverables

- [Workstation onboarding and endpoint access policy](04-Active-Directory/Day-3-Domain-Workstation-and-Endpoint-Policy.md)
- [HD-002: Domain password recovery](05-Help-Desk-Tickets/HD-002-Domain-Password-Recovery.md)
- [SOC-002: Password reset and change correlation](06-SOC-Investigations/SOC-002-Password-Reset-and-Change-Correlation.md)
- [Updated isolated domain topology](07-Architecture/Day-3-Domain-Lab-Topology.md)
- [Day 3 redacted screen-photo evidence](08-Evidence-Screenshots/Day-3-Domain-Workstation-and-Security-Evidence.pdf)

### Next milestones

Verify GPO scope and actual application on the domain workstation, check effective auditing, Defender and firewall configuration, test the workstation's security controls, and investigate additional authentication events. Confirm coordinated VM snapshots. The custom GPO is configured in the editor; its enforcement has not yet been validated. The earlier Day 2 password-recovery ticket for the fictional HR employee still awaits that employee's sign-in test.

### SOC-003 — Network port and process investigation (bonus exercise)

**December 24, 2026 | Physical home-lab endpoints**

- Enumerated listening TCP ports on the Windows desktop and correlated port 5432 with `postgres.exe` and ports 8000, 8089 and 9997 with `splunkd.exe`.
- Verified the PostgreSQL executable path within Splunk, checked its valid Splunk LLC digital signature, and identified the reported parent process as `splunk-supervisor.exe`.
- Observed five local loopback TCP connections. A separate physical Windows laptop could not connect to the database port; the reason for the failed connection and broader network exposure remain unverified.
- Assessed the observed activity as consistent with the installed application; no containment or configuration changes were made.

[Investigation report](06-SOC-Investigations/SOC-003-Network-Port-and-Process-Investigation.md) | [Redacted terminal evidence](08-Evidence-Screenshots/SOC-003-Redacted-Evidence.pdf)

## Day 4 — Collaborative service desk, identity and remote access

**December 25, 2026 | Authorized home lab**

- Validated the endpoint sign-in banner and observed the administrator credential prompt for a standard user. A simulated password reset remained open at the end of Day 4 after policy rejection; [HD-003 was resolved on Day 5](05-Help-Desk-Tickets/HD-003-Password-Recovery.md).
- Investigated wired-to-wireless connectivity with ARP, IP configuration and a restricted firewall test. The laptop-to-desktop ping improved from timeout to 4/4 replies, then the temporary rule was removed.
- Assessed available RAM across three physical systems and reused the existing Windows 11 guest rather than adding another VM.
- Onboarded a second operator using an individual standard domain account; verified current account settings and correlated its creation with Security Event ID 4720.
- Preserved the isolated domain adapter, added a separate host-only network path, established a static guest address, and implemented IP-restricted local TCP forwarding for RDP.
- Independently compared the client's presented certificate thumbprint with the guest certificate. Resolved a remote-login authorization failure through the workstation's local Remote Desktop Users group.
- Verified the remote client display, workstation identity and standard-user command context. Live session auditing, full effective-policy validation and a separate simultaneous-operation test remain follow-up items.

[Day 4 technical report and sanitized evidence register](04-Active-Directory/Day-4-Collaborative-Service-Desk-and-Remote-Access.md)

Public evidence is presented as transcribed observations; raw screen photos and identifying network details are not published.

## Day 5 — Password Recovery and SOC Log Investigation

**December 26, 2026**

Today I went back to an unresolved password reset ticket from Day 4. I checked the Active Directory password policy, successfully reset the employee's password without weakening the policy, and verified the employee could sign into the workstation.

I then investigated the Windows Security logs and traced the administrator password reset, employee password change and successful workstation login. I also learned the difference between an initial interactive sign-in and a workstation unlock when reviewing Event 4624.

I'm starting a dedicated knowledge base alongside the service desk tickets and SOC investigations so I can document each fix and refer back to it as the lab grows.

- [Day 5 lab notes and evidence register](04-Active-Directory/Day-5-Password-Recovery-and-Security-Audit.md)
- [HD-003 — Password recovery](05-Help-Desk-Tickets/HD-003-Password-Recovery.md)
- [SOC-004 — Authentication event investigation](06-SOC-Investigations/SOC-004-Authentication-Event-Correlation.md)
- [KB-001 — Active Directory password recovery](09-Knowledge-Base/KB-001-Active-Directory-Password-Recovery.md)

**Next up:** Review account lockout controls, test failed authentication and account recovery, and continue working toward SIEM monitoring.

## Project Roadmap

- [x] Network discovery
- [x] Local connectivity troubleshooting
- [x] Firewall investigation
- [x] DNS resolution testing
- [x] Additional network diagnostics (TCP port discovery and reachability test)
- [x] Windows Server installation
- [x] Active Directory configuration
- [x] Organizational unit management
- [x] User and group administration
- [x] Initial Group Policy configuration in editor
- [ ] Effective Group Policy and security control validation (banner and UAC behavior observed on Day 4; full validation pending)
- [x] Initial help desk ticket simulation (password reset)
- [x] SOC audit investigation (Event 4724)
- [x] Domain controller baseline snapshot
- [x] Domain client join and employee sign-in
- [x] HD-002 password recovery and SOC-002 audit correlation
- [x] SOC-003 port-to-process investigation and LAN reachability test
- [x] Day 4 second-operator onboarding and account creation audit (Event 4720)
- [x] Day 4 local remote workstation connectivity and group-based access troubleshooting
- [x] HD-003 password recovery and successful workstation sign-in.
- [x] SOC-004 password reset, password change, sign-in and unlock event investigation.
- [x] First knowledge base article (KB-001).
- [ ] Account lockout and failed-authentication testing.
- [ ] RDP logon audit correlation, negative access testing, remaining help desk tickets and security event investigations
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
- Windows 11 domain onboarding and identity validation
- Workstation Group Policy configuration and least-privilege review
- TCP listener and connection enumeration
- Process-to-port correlation, executable and signature verification
- Parent-process investigation and scoped LAN exposure testing
- Hardware resource assessment and collaborative lab planning
- Host-only networking, static address assignment and scoped TCP forwarding
- Remote Desktop certificate verification and local security group troubleshooting

## Disclaimer

This project is conducted in a personal home lab for educational and professional development purposes.

Sensitive network information is excluded from public documentation.

## Author

Ali Radhi

Aspiring IT Support and Cybersecurity Professional

GitHub: https://github.com/AliRadhi-Cyber
