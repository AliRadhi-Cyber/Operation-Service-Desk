# SOC-004 — Tracing a Password Reset Through Windows Logs

**Analyst:** Ali Radhi  
**Date:** December 26, 2026  
**Related ticket:** HD-003

### What I was looking for

I wanted to verify that the reset I performed on James Carter's test account was actually recorded, that he changed his own password afterward, and that his workstation login was successful.

I used PowerShell to filter Security events on the domain controller and workstation. I looked at the event ID, timestamp, account involved and the event outcome.

### Results

| Time (local) | Event | Result |
|---|---|---|
| 10:36:21 AM | 4724 | Administrator reset the password — Audit Success |
| 10:41:59 AM | 4723 | Employee changed their own password — Audit Success |
| 10:42:00 AM | 4624 | Successful interactive logon — Type 2 |
| 11:06:49 AM | 4624 | Successful workstation unlock — Type 7 |

The 4724 timestamp matched the password update shown in Active Directory. The next two events showed a successful employee password change followed by a successful interactive login. The later event was a workstation unlock, not another initial sign-in.

The interactive logon event also showed that the token was not elevated. This tells me about that session, but it does not tell me every permission the user has.

### My conclusion

Everything I observed matched the password recovery process I carried out in the lab. I classified the activity as expected and authorized. No containment was needed for those events.

I did not review every event on the network or perform a separate compromise investigation. I identified an account lockout policy hardening opportunity that I will explore in a future session. The exact settings are kept private.
