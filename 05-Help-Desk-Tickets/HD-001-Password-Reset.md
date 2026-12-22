# HD-001 — Employee password reset

**Operation Service Desk | December 22, 2026 | Simulated support ticket**

| Field | Value |
|---|---|
| Requester | Emily Johnson (fictional HR employee) |
| Account | OSD\ejohnson |
| Technician | Ali Radhi |
| Priority | Medium (lab classification) |
| Asset | OSD-DC01.osd.test |
| Status | Reset verified; awaiting client sign-in confirmation |

## Request
Employee reports forgetting the domain password and being unable to sign in. This is a simulated user report; no actual client authentication failure was captured. Identity verification is assumed completed as part of the simulated workflow. In production, verify the requester using the approved policy before a reset.

## Triage
Ran `Get-ADUser ejohnson -Properties LockedOut,Enabled,PasswordLastSet`.

- Enabled: True
- LockedOut: False
- PasswordLastSet: blank, consistent with the first-logon password change requirement configured during onboarding.

No unlock was needed. A password reset was appropriate for the reported issue.

## Remediation and troubleshooting
1. In ADUC, located Emily Johnson in Human Resources and selected Reset Password.
2. First attempt returned a password-policy rejection. The system did not identify the precise failed criterion.
3. Queried `Get-ADDefaultDomainPasswordPolicy`; reviewed minimum length (7), complexity enabled, history (24), min age (1 day), max age (42 days), lockout threshold (0, disabled), observation window/duration (10 minutes), reversible encryption disabled.
4. Retried with a fresh temporary password following the stronger lab guidance (at least 16 characters, varied character classes, no username/name or reused password). Kept the requirement to change it at the next login; no password is stored in artifacts. No policy was weakened.
5. ADUC displayed the password change success confirmation. The exact initial rejection cause is unconfirmed.

## Validation and handoff
The successful administrative reset was correlated with Security Event 4724 at 11:14:36 AM (VM-displayed local time). Target ejohnson, initiating account Administrator, domain OSD, Audit Success. See [SOC investigation](../06-SOC-Investigations/SOC-001-Password-Reset-Audit.md).

A domain-joined workstation has not been configured, so successful sign-in and first-login password change remain outstanding. Do not close the ticket as fully resolved until the fictional employee can authenticate and confirm access in the lab. A temporary password would be delivered using an approved secure method in a real environment.

## Evidence
[Redacted screen photo portfolio](../08-Evidence-Screenshots/Day-2-AD-IAM-SOC-Evidence.pdf), records 16–20.

## Reference
[Microsoft Learn – Reset a user password](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage-user-accounts-in-windows-server)
