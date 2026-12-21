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

## Project Roadmap

- [x] Network discovery
- [x] Local connectivity troubleshooting
- [x] Firewall investigation
- [x] DNS resolution testing
- [ ] Additional network diagnostics
- [ ] Windows Server installation
- [ ] Active Directory configuration
- [ ] Organizational unit management
- [ ] User and group administration
- [ ] Group Policy configuration
- [ ] Help Desk ticket simulations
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

## Disclaimer

This project is conducted in a personal home lab for educational and professional development purposes.

Sensitive network information is excluded from public documentation.

## Author

Ali Radhi

Aspiring IT Support and Cybersecurity Professional

GitHub: https://github.com/AliRadhi-Cyber
