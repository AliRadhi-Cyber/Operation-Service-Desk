# Day 2 — Windows Server and Active Directory deployment

**Operation Service Desk | Ali Radhi | December 22, 2026**

## Scope
Hands-on isolated home lab, not a production environment. Built the first domain controller for a simulated company to practice service desk identity administration and SOC auditing. The existing SOC workstation VM was not repurposed. Physical host and lab guest are distinct.

## Infrastructure configuration
| Item | Value |
|---|---|
| Hypervisor | Oracle VirtualBox |
| VM and computer name | OSD-DC01 |
| OS | Windows Server 2025 Standard Evaluation (Desktop Experience) |
| VM resources | 4 GB RAM; 2 vCPUs; 80 GB virtual disk (configured) |
| Intended isolated internal network | OSD-LAB; no default gateway |
| Static IPv4 / subnet | 10.10.10.10 / 255.255.255.0 |
| Preferred DNS (configured before promotion) | 10.10.10.10 |
| Forest and domain | osd.test |
| NetBIOS domain | OSD |
| Domain / forest functional levels | Windows Server 2025 |
| DC capabilities | Writable DC, global catalog, DNS |
| AD database and logs | C:\Windows\NTDS |
| SYSVOL | C:\Windows\SYSVOL |

The internal network name is based on the lab configuration plan; final VirtualBox adapter settings should be checked before the workstation is attached. No Internet gateway is intended on this internal segment. Passwords and recovery credentials are excluded.

## Deployment sequence
1. Provisioned the VM and installed Server 2025 on the 80 GB virtual disk. Declared the initial Administrator password privately.
2. Renamed the guest OSD-DC01 and configured static IPv4 and DNS. Initial `ipconfig /all` showed DHCP enabled and an APIPA address; repeated configuration and verified DHCP disabled and 10.10.10.10/24.
3. Installed Active Directory Domain Services and management tools through Server Manager.
4. Promoted the server to the first domain controller of the new osd.test forest. Selected DNS and global catalog, set a separate DSRM password, retained default directory paths, and passed the prerequisite checks. DNS delegation warning was expected for this new standalone lab zone without a parent DNS authority. The server rebooted.
5. Verified domain context and the DC using PowerShell. Corrected an initial misspelling in the LDAP SRV lookup.
6. Created the Operation Service Desk OU and seven child OUs; onboarded five fictional users with temporary passwords requiring a change at first sign-in.
7. Created five department security groups and verified each member using PowerShell.

## Validation commands and observed results
| Command | Result |
|---|---|
| `hostname` | OSD-DC01 |
| `ipconfig /all` | 10.10.10.10/24, DHCP No, DNS 10.10.10.10, blank gateway before promotion |
| `whoami` | osd\administrator |
| `Get-ADDomain` | DNSRoot and forest osd.test; Windows2025Domain |
| `Get-ADDomainController` | OSD-DC01.osd.test, 10.10.10.10, Enabled=True, IsGlobalCatalog=True, IsReadOnly=False |
| `nslookup -type=SRV _ldap._tcp.dc._msdcs.osd.test` | LDAP SRV target osd-dc01.osd.test, port 389, priority 0, weight 100; address 10.10.10.10 |
| `nslookup OSD-DC01.osd.test 10.10.10.10` | Returned 10.10.10.10 |
| `net share` | NETLOGON and SYSVOL present |
| `dcdiag /test:Advertising /test:SysVolCheck /test:NetLogons` | Connectivity, Advertising, SysVolCheck and NetLogons passed |

Both successful DNS lookups showed an initial timeout and unknown DNS server name. Forward/SRV resolution succeeded, but reverse lookup and cause of the timeout remain unverified. The selected DCDiag tests passed; this is not a comprehensive production health or client connectivity test.

## OU and group design

Parent: `OU=Operation Service Desk,DC=osd,DC=test`. Child OUs: IT Support, Cybersecurity, Human Resources, Finance, Operations, Workstation (singular as actually shown in ADUC), Security Groups.

| Employee (fictional) | Logon | OU | Verified group |
|---|---|---|---|
| James Carter | jcarter | IT Support | SG-IT-Support |
| Sarah Mitchell | smitchell | Cybersecurity | SG-Cybersecurity |
| Emily Johnson | ejohnson | Human Resources | SG-Human-Resources |
| Michael Davis | mdavis | Finance | SG-Finance |
| Daniel Wilson | dwilson | Operations | SG-Operations |

The group creation procedure selected Global scope and Security type. Membership for each employee was confirmed through `Get-ADGroupMember <group-name>`. No resource ACLs, delegated help desk permissions, or privileged account memberships were configured as part of this exercise; role membership is the foundation for future least-privilege access control. The initial group lookup typo (Supoort) was corrected without changing AD.

## Evidence
[Day 2 redacted screen photo portfolio](../08-Evidence-Screenshots/Day-2-AD-IAM-SOC-Evidence.pdf). Screenshots are user-supplied photos of actual screens, not generated reproductions. Sensitive unique identifiers and irrelevant physical surroundings are excluded or masked.

## Baseline snapshot
The lab operator confirmed completion of the powered-off VirtualBox baseline snapshot after the session. This provides a rollback point, not a backup.

## Remaining work
- Confirm VirtualBox internal networking before joining a client.
- Configure a separate domain-capable Windows client VM and join osd.test. Validate user sign-in, mandatory password change and DNS from that client.
- Investigate DNS timeout / reverse DNS naming, verify audit policy and review 4720 user-creation events.
- Design and test account lockout, stronger password policy and delegated least-privilege help desk permissions.
- Configure share and NTFS access using groups, test allowed and denied access, then forward events to a SIEM as appropriate.

## References
- [Microsoft Learn – Install Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- [Microsoft Learn – DCDiag](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag)
- [Microsoft Learn – Manage user accounts in Windows Server](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage-user-accounts-in-windows-server)
