# Day 4 — Collaborative Service Desk, Identity & Remote Access

**Date:** December 25, 2026  
**Environment:** Authorized personal home lab (Windows Server 2025, Active Directory, Windows 11, Oracle VirtualBox)  
**Status:** Remote workstation onboarding and access demonstrated; follow-up validation remains open.

## Executive summary

The lab was expanded from a single-operator exercise into a collaborative IT support environment. A second operator was onboarded with an individual domain account and gained Remote Desktop access to the existing domain-joined Windows 11 workstation from a separate physical laptop. The solution reused available hardware, preserved the domain controller's isolated VirtualBox network, and did not require a new workstation VM.

This was a training environment, not a production IT department or client engagement. The second operator's personal identity and account name are omitted in this public report.

## Objectives

- Validate Day 3 endpoint controls and resume a simulated service desk password ticket.
- Troubleshoot wired-to-wireless connectivity using IP configuration, ARP and a narrowly scoped firewall test.
- Assess memory capacity before provisioning another virtual machine.
- Provision a standard Active Directory account and audit its creation.
- Design independent remote workstation access without sharing the physical desktop.
- Apply, test and troubleshoot remote access authorization, firewall scope and server certificate identity.

## 1. Endpoint control and help desk recovery

The custom authorized-use sign-in banner was observed on the domain-joined workstation. Later, a standard-user attempt to change Remote Desktop settings triggered an administrator credential prompt. Both observations are consistent with the intended endpoint policy; the effective GPO source and all other settings have not yet been comprehensively validated.

**HD-003 (simulated password reset): Open.** The account status query showed the fictional employee's account enabled and not locked. A secure-string password reset attempt was rejected with Active Directory error 1325 (length, complexity or history requirements). A repeat used the same candidate. No password was disclosed and no policy was weakened. The actual failed requirement and eventual recovery were not determined. Next: inspect the domain and applicable resultant password policy, choose a compliant password, and verify successful sign-in and audit records.

## 2. Physical network investigation

| Test | Observed outcome |
|---|---|
| Interface identification | One wired endpoint and one Wi-Fi endpoint, with a shared IPv4 gateway |
| Initial ICMP tests | Echo requests timed out in both directions; four packets lost in the recorded desktop-to-laptop test |
| Neighbor resolution | Both hosts had learned their peer's MAC address; neighbor state Stale |
| Firewall profile | Physical desktop's active interface was Public |
| Restricted inbound ICMP test | A temporary rule allowed only echo requests from the peer's IPv4 address on the relevant interface |
| Laptop-to-desktop retest | 4 sent, 4 received, 0% loss; 4 ms recorded average round-trip time |
| Rollback | Temporary test rule removal command completed without an error |

The controlled before/after result supports inbound firewall filtering as the cause of the original laptop-to-desktop ping failure. The reverse ping failure was not independently resolved. Stale neighbor entries alone do not prove current connectivity.

## 3. Resource assessment and design decision

Task Manager showed 4 GB installed RAM on the second operator's laptop, with approximately 402 MB available and 89% utilization. The virtualization desktop showed 16 GB installed, about 1.8 GB available and 89% utilization; a separate 8 GB laptop was already committed to another workload. Instead of adding another Windows VM or interrupting an existing workload, the team reused the current Windows 11 guest.

A supervised Quick Assist trial was completed as reported by the lab operator, but it shared the physical desktop and did not meet the independent-work requirement. Remote Desktop to the guest was chosen instead.

## 4. Identity and access management

A new individual domain user was provisioned through Active Directory Users and Computers in the IT Support OU. The initial account was verified with PowerShell.

| Validation | Observed |
|---|---|
| Enabled | True |
| Locked out | False |
| Initial domain group membership | Domain Users |
| Password not required | False |
| First logon password change | Required at provisioning |
| Account creation audit | Security Event ID 4720; Administrator was the initiating account |
| Workstation identity | First interactive sign-in confirmed with whoami and hostname |

The first-login password change was required by configuration; the resulting password timestamp was not re-queried. Account-creation event attributes reflect the state at creation, not necessarily the final account state. The current account status was checked separately.

## 5. Remote access implementation

The original workstation adapter remained attached to the isolated domain segment. A second host-only adapter was added to the Windows 11 guest, without a default gateway. DNS address registration was disabled on that adapter to reduce the chance of introducing a host-only address into domain DNS. The DHCP allocation range was inspected and a static host-only address selected outside that range.

Remote Desktop was enabled on the guest. Connection tests from the physical desktop to the guest's RDP TCP listener succeeded before and after the firewall adjustment and the static address change. The guest TCP rule was scoped to the host-only interface and host source address; the unused UDP rule was disabled. A TCP port proxy on the physical desktop forwarded connections from a specific local LAN listener to the guest, with a source-IP-restricted inbound firewall rule configured for the second operator's laptop. No internet-router port forwarding was requested or performed in the documented procedure.

The following logical diagram omits live addressing and ports:

```mermaid
flowchart LR
  A["Second operator laptop"] -->|"RDP on trusted local LAN"| H["Physical virtualization host"]
  H -->|"Scoped TCP proxy / host-only link"| W["Windows 11 lab workstation"]
  W <-->|"Existing isolated virtual domain network"| D["Windows Server domain controller"]
  H --- L["Local operator workstation controls"]
```

**Security boundary:** The source-IP rule limits network access but is not cryptographic device identity. Account authentication and the effective Remote Desktop authorization remain essential. This is a local training design, not a recommendation to expose RDP to the internet. A TCP proxy can cause the guest to log the proxy's source address rather than the original laptop address; review the physical-host logs for client attribution. A trusted internal certificate and additional access controls would be preferable for ongoing use.

## 6. Certificate identity verification

The client displayed an untrusted-certificate warning for the lab workstation. The certificate subject and issuer were the same, the validity period covered the session date, and the details showed an RSA 2048-bit public key and server authentication usage. The full 40-character certificate thumbprint presented on the laptop was independently compared against the certificate stored in the guest's Remote Desktop certificate store, with an exact match. The connection warning was accepted for the verified lab endpoint; installing the certificate as a trusted root or permanently suppressing warnings was not part of the documented procedure.

This verifies the observed certificate against the known local copy, not against a trusted public certification path.

## 7. RDP authorization incident and resolution

- **Symptom:** The connection reached the workstation but Windows denied remote login because the account was not authorized.
- **Investigation:** The guest's local Remote Desktop Users group was initially empty.
- **Remediation:** Added only the new domain account to the workstation's local Remote Desktop Users group and verified the resulting membership. Domain Admins membership was not required.
- **Result:** The laptop displayed the RDP connection bar and the guest desktop. The initial identity command ran in a leftover elevated administrator PowerShell window; this was identified as a privilege-handling issue. A fresh normal Command Prompt verified the intended standard domain user and the correct guest hostname.
- **Limitations:** The inherited SESSIONNAME environment value was Console; a direct live-session query and Security Event 4624 Logon Type 10 correlation were proposed but not captured. The connection itself and the standard-user command context are evidenced by the remote client display. Concurrent independent operation on the physical host and guest was not separately recorded.

## 8. Public-safe evidence register

The observations below are transcribed summaries of the lab's actual screen-photo evidence, not synthetic terminal screenshots. Raw photos are intentionally not published to avoid exposing home surroundings, personal files, IP/MAC addresses, account identifiers, SIDs, certificate thumbprints, or other private configuration.

| Evidence | Observed finding |
|---|---|
| D4-E01 | Endpoint sign-in banner and separate standard-user administrator credential prompt |
| D4-E02 | Enabled/unlocked fictional user; attempted reset rejected with error 1325 |
| D4-E03 | Two hosts' interface configuration, Public profile and failed peer pings |
| D4-E04 | Peer MAC addresses learned in both neighbor tables; temporary ICMP rule and successful 4/4 ping; removal command |
| D4-E05 | RAM capacity and current utilization on three physical systems |
| D4-E06 | Account provisioning, current account flags, Domain Users membership and Security Event 4720 |
| D4-E07 | Standard domain account and correct guest hostname at first workstation login |
| D4-E08 | Existing isolated adapter preserved; host-only adapter added; DHCP range and static address validated |
| D4-E09 | Remote Desktop enabled; successful guest listener TCP tests and successful client-to-host TCP test |
| D4-E10 | Certificate subject, validity and matching thumbprint on both client and guest |
| D4-E11 | Remote-login denial, initially empty Remote Desktop Users group, targeted membership update |
| D4-E12 | Laptop remote-session display; standard account and guest hostname confirmed in normal CMD |

## 9. Follow-up work

- HD-003: complete the outstanding compliant password reset and verify the outcome.
- HD-004 (proposed): second operator workstation health and connectivity assessment; results not yet collected.
- Verify active RDP session with a session query, correlate Security Event 4624 Logon Type 10 on the workstation, and inspect host-side network records for attribution.
- Verify effective firewall filters and Network Level Authentication; conduct a negative access test from an unauthorized LAN endpoint; preserve rollback instructions and disable the proxy/rule when not needed.
- Ensure the original domain DNS record contains only the appropriate domain network address; validate effective GPO and remaining security settings.
- Configure GitHub collaborator access and ticket assignment, and begin Splunk ingestion and alerting. These are future tasks, not completed achievements.

## Skills demonstrated

Active Directory user provisioning; group-based authorization; Windows Security event analysis; Windows Firewall; ARP and TCP troubleshooting; DHCP and static addressing; VirtualBox networking; TCP forwarding; remote desktop support; certificate thumbprint verification; least-privilege troubleshooting; hardware resource assessment; structured incident documentation; collaborative lab design.
