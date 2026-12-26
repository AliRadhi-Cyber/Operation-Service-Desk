# Day 5 — Password Recovery and Windows Security Logs

**December 26, 2026 — Ali Radhi**

Today I picked up where I left off yesterday with a password reset ticket for James Carter, one of the fictional employees in my Active Directory home lab.

Yesterday, I tried resetting his password but kept getting a password policy error (1325). Instead of changing the policy just to get the password reset to work, I wanted to understand what was going on and resolve the issue properly.

### What I did

- Checked the default domain password policy using PowerShell.
- Checked whether James had a separate password policy assigned to his account. No fine-grained policy was returned.
- Reset his password using a secure PowerShell prompt instead of typing the password into the command itself.
- Checked his account to make sure it was enabled, wasn't locked out, and that the password reset had taken effect.
- Set the account to require a password change the next time he signed in.
- Signed into the domain-joined Windows 11 workstation as the test employee, changed the temporary password and verified the user and computer using `whoami` and `hostname`.

I was able to restore access without changing the domain password policy. I can't say exactly which requirement caused yesterday's reset to fail, but I confirmed that the new reset went through.

### The SOC side of the lab

I didn't want to stop once the login worked. I went back to the security logs to see whether I could trace what happened from start to finish.

| Time (local) | Event ID | What I found |
|---|---|---|
| 10:36:21 AM | 4724 | The administrator successfully reset James's password. |
| 10:41:59 AM | 4723 | James successfully changed his own password. |
| 10:42:00 AM | 4624 | James successfully signed into the workstation (Logon Type 2). |
| 11:06:49 AM | 4624 | James unlocked the workstation later in the session (Logon Type 7). |

The reset and change events came from the domain controller. The login and unlock events came from the workstation. Both password events were marked Audit Success.

One thing that stood out to me was that the password reset event had the exact same timestamp as the password update in Active Directory. The successful login was recorded just one second after the employee changed their password.

I also initially found a successful logon event with Logon Type 7. I learned that this was actually a workstation unlock, not the original sign-in. After going through the earlier results, I found the Type 2 event I was looking for.

### What I learned

This exercise helped me understand how IT support and SOC work can overlap. On the service desk side, I needed to get the user back into their account. On the security side, I needed to verify who reset the password, who changed it, and when the employee signed in.

I also ran into a couple of PowerShell errors while filtering the logs. I corrected the syntax and made sure I was searching for the right event ID on the right machine.

### Evidence from the session

| Evidence | What it shows |
|---|---|
| D5-E01 | Default password policy and resultant policy check |
| D5-E02 | Successful secure password reset |
| D5-E03 | Enabled, unlocked account and updated password timestamp |
| D5-E04 | Verified employee identity and workstation |
| D5-E05 | Administrator password reset audit (4724) |
| D5-E06 | Employee password change audit (4723) |
| D5-E07 | Initial interactive sign-in (4624, Type 2) |
| D5-E08 | Later workstation unlock (4624, Type 7) |

These are descriptions of the results I observed in the lab. Raw screenshots, account login names, network details and security identifiers are not included in the public documentation.

### What's next

While looking through the policy, I noticed an opportunity to improve account lockout controls. I left the existing policy alone today. I'd like to test failed logins, account lockouts and account recovery next, then look at how those events can be monitored through a SIEM.

I'm also starting a knowledge base for the project. I received some helpful advice on LinkedIn about writing up each fix so I can refer back to it later and use it to prepare for interviews.
