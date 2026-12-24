# SOC-002 — Password reset and user password change correlation

**Operation Service Desk | December 24, 2026 | Ali Radhi**

## Objective

Correlate domain-controller security audit events with a service desk request and a subsequent user sign-in. All systems and accounts are part of an authorized home-lab simulation.

## Evidence and timeline

On OSD-DC01, opened Event Viewer > Windows Logs > Security and filtered for 4723 and 4724. Examined the events' subject, target account, audit result, and time; compared those fields against the password recovery workflow in [HD-002](../05-Help-Desk-Tickets/HD-002-Domain-Password-Recovery.md).

| Field | Event 4724 | Event 4723 |
|---|---|---|
| Logged time (VM display) | 12/24/2026 1:13:05 PM | 12/24/2026 1:15:04 PM |
| Computer | OSD-DC01.osd.test | OSD-DC01.osd.test |
| Source | Microsoft Windows security auditing | Microsoft Windows security auditing |
| Task category | User Account Management | User Account Management |
| Subject | OSD\\Administrator | OSD\\jcarter |
| Target | OSD\\jcarter | OSD\\jcarter |
| Result | Audit Success | Audit Success |
| Interpretation | Administrative password reset | User-initiated password change |

The events were 119 seconds apart. A subsequent Windows 11 session showed `whoami` = osd\\jcarter and `hostname` = OSD-WS01. The observed group token included OSD\\SG-IT-Support. This independent client evidence supports the ticket's closure; the two password events alone would not establish a successful workstation logon.

## Assessment

Expected, authorized activity for the simulated password recovery ticket. No containment was necessary. Audit Success describes the recorded operation, not its business authorization. In an enterprise, a password reset without a matching authorized request, or a change involving a privileged or unusual account, would warrant further investigation under the incident response process.

## Follow-up

Review effective workstation audit policy and collect a successful logon (4624), controlled failed logon (4625), and special logon (4672) where appropriate. These events were not collected during this session.

[Redacted screen-photo evidence](../08-Evidence-Screenshots/Day-3-Domain-Workstation-and-Security-Evidence.pdf). No passwords or internal account identifiers such as SIDs and logon IDs are retained in the public evidence.
