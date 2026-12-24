# HD-002 — Forgotten domain password

**Operation Service Desk | December 24, 2026 | Simulated support ticket**

| Field | Value |
|---|---|
| Requester | James Carter (fictional IT Support employee) |
| Account | OSD\\jcarter |
| Technician | Ali Radhi |
| Classification | Identity and access / password recovery |
| Priority | P3 / Medium (lab classification) |
| Affected asset | OSD-WS01 |
| Status | Resolved — user sign-in verified |

## Reported issue

During first workstation onboarding, the fictional employee's domain password was forgotten. The scenario became a service desk exercise rather than a reason to recreate the account. The requester's identity is treated as verified for this simulation; in a real service desk, identity and authorization must be established before an account reset.

## Triage

Ran `Get-ADUser jcarter -Properties Enabled,LockedOut,PasswordLastSet` on the domain controller.

- Account enabled: True
- Locked out: False
- PasswordLastSet: blank, consistent with a pending first-logon password change.

An unlock or reactivation was not necessary. No failed logon event was collected as part of this ticket.

## Resolution

Used an authorized administrative account to reset the domain password. Entered the temporary password into a secure PowerShell prompt rather than exposing it in the command or ticket. Required the user to change the password at next logon. No temporary or final password is recorded.

Representative administrative commands used in the workflow:

    $pw = Read-Host -AsSecureString
    Set-ADAccountPassword jcarter -Reset -NewPassword $pw
    Set-ADUser jcarter -ChangePasswordAtLogon $true

The client confirmed the password change. Signed in on OSD-WS01 as the fictional user, confirmed the account and hostname, and reviewed the group token for OSD\\SG-IT-Support. The standard-user elevation prompt was not bypassed.

## Verification and closure

| Local VM clock | Evidence |
|---|---|
| 1:13:05 PM | Domain controller Security Event 4724, Audit Success — administrator reset jcarter |
| 1:15:04 PM | Security Event 4723, Audit Success — jcarter changed own password |
| 1:18 PM (screen clock) | Workstation session and identity/group verification visible |

Elapsed time between the two audited password operations: 1 minute, 59 seconds (not total ticket resolution duration).

Restored access was confirmed in the lab, so the ticket can be closed. See [SOC-002](../06-SOC-Investigations/SOC-002-Password-Reset-and-Change-Correlation.md) for event correlation and [evidence](../08-Evidence-Screenshots/Day-3-Domain-Workstation-and-Security-Evidence.pdf) for screenshots.
