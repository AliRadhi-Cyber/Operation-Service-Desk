# HD-003 — Forgotten Password

| Field | Details |
|---|---|
| Employee | James Carter (fictional) |
| Technician | Ali Radhi |
| Opened | December 25, 2026 |
| Resolved | December 26, 2026 |
| Status | Closed |

### Issue

James reported that he forgot his password. My first attempts to reset it during Day 4 were rejected by Active Directory with error 1325.

### Troubleshooting and fix

I checked the default and resultant password policies before attempting another reset. No separate fine-grained policy was returned. I chose a new temporary password that met the applicable requirements and performed the reset using a secure input prompt.

The password reset worked without an error. I verified the account was enabled, not locked and that the password timestamp had been updated. I required a password change at the next logon, then tested the employee's sign-in on the domain workstation.

I confirmed the employee changed the temporary password and was able to access the workstation. I also verified the reset, password change and sign-in through the Windows Security logs.

### Root cause and outcome

The employee reported a forgotten password. The previous reset candidate had been rejected by the password policy, but the exact requirement it failed is not known.

Access was restored without changing the security policy. Ticket closed.

Related notes: SOC-004 and KB-001.
