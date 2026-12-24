# Day 3 — Domain workstation onboarding and endpoint access policy

**Operation Service Desk | December 24, 2026 | Ali Radhi | Isolated home lab**

## Goal

Connect a Windows client to the existing Active Directory domain, validate a fictional employee's sign-in, and begin a workstation-specific security standard. This is a simulated enterprise environment, not a production deployment.

## Workstation build

| Item | Configuration |
|---|---|
| Virtual machine | OSD-WS01 |
| Hypervisor | Oracle VirtualBox |
| Guest OS | Windows 11, 64-bit, domain-capable edition |
| RAM / processors | 4 GB / 2 vCPUs |
| Virtual disk | 80 GB dynamically allocated VDI |
| Firmware | UEFI; Secure Boot enabled; TPM 2.0 |
| Intended network | Internal Network, OSD-LAB |
| IPv4 | 10.10.10.20/24 |
| DNS | 10.10.10.10 (OSD-DC01) |
| Default gateway | None on isolated network |
| AD domain | osd.test (NetBIOS: OSD) |

I selected the Windows client installation ISO, created a separate virtual disk, and completed Windows setup. I temporarily used NAT to complete the setup workflow; the final lab design uses the private internal network. The installed edition was not separately recorded with a version/edition command.

## Network and domain discovery

On OSD-DC01, checked DNS and queried the LDAP service locator record. On the client, assigned the static IPv4 address and the domain controller as DNS server. The client successfully reached the controller and discovered the domain.

| Command | Observed result |
|---|---|
| Resolve-DnsName _ldap._tcp.dc._msdcs.osd.test -Type SRV -Server 10.10.10.10 | LDAP SRV record returned the domain controller |
| ipconfig /all | Client address 10.10.10.20, DNS 10.10.10.10 |
| ping 10.10.10.10 | Four replies; 0% packet loss |
| nslookup osd-dc01.osd.test | Forward answer 10.10.10.10; initial timeout and server name Unknown |
| nltest /dsgetdc:osd.test | Domain controller and forest discovered; command completed successfully |

Initial discovery attempts failed from command/domain-name typos. Correcting them and using the full domain name succeeded. The initial DNS timeout did not prevent the forward lookup or DC discovery; its cause remains unverified.

## Domain membership and user validation

Used Windows Computer Name/Domain Changes to join osd.test. The system showed the welcome confirmation, and the workstation subsequently authenticated as OSD\\jcarter. Verified identity using `whoami`, the device name using `hostname`, and the group token using `whoami /groups`. The token showed OSD\\SG-IT-Support and standard-user membership. An attempt to elevate PowerShell presented an administrator credential prompt; no elevation was required to perform identity checks.

The forgotten-password scenario was resolved separately in [HD-002](../05-Help-Desk-Tickets/HD-002-Domain-Password-Recovery.md). [SOC-002](../06-SOC-Investigations/SOC-002-Password-Reset-and-Change-Correlation.md) records the associated audit events.

## OSD-Endpoint-Access-Standard

I created this GPO to give Operation Service Desk workstations a defined access and auditing baseline. Scope: the Workstation OU under Operation Service Desk, not the entire domain. The OU link is shown enabled and not enforced; movement of OSD-WS01 into the OU and removal of the earlier domain-level link were reported completed, but require a final verification.

| Control | Configured in GPO editor | Purpose |
|---|---|---|
| Interactive logon message title and text | Operation Service Desk authorized-access notice | Notify users of authorized access and monitoring |
| Interactive logon: Machine inactivity limit | 600 seconds (10 minutes) | Reduce unattended session exposure |
| UAC: elevation prompt for standard users | Prompt for credentials on the secure desktop | Require authorized administrative credentials |
| Audit Logon | Success and Failure | Record successful and unsuccessful logon activity |
| Audit Logoff | Success | Record successful logoff activity |
| Audit Special Logon | Success | Record logons with special privileges |

These settings were observed **in the GPO editor**. Their application and behavior on the workstation have not yet been tested. The credential prompt observed earlier demonstrates existing standard-user behavior, not proof of this GPO's effect.

## Next validation

- Verify workstation OU placement and that no unintended domain-level policy link remains.
- Review the effective audit policy, including the advanced audit subcategory override setting.
- Review Defender and firewall settings before adding controls.
- Run `gpupdate /force` on OSD-WS01; capture elevated `gpresult /r /scope computer` and `auditpol /get /category:*`.
- Test sign-in notice, inactivity lock, standard-user elevation and controlled successful/failed logon events.
- Confirm coordinated VM snapshots; completion is not yet recorded.

## Evidence

[Day 3 redacted screen-photo evidence](../08-Evidence-Screenshots/Day-3-Domain-Workstation-and-Security-Evidence.pdf). The evidence is cropped from actual lab photos; it does not contain credentials or household device identifiers.
