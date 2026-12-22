# SOC-001 — Administrative password reset audit

**Operation Service Desk | December 22, 2026 | Authorized home-lab exercise**

## Objective
Correlate an observed Windows security event with an authorized service desk change (HD-001), distinguishing an administrative password reset from suspicious or unauthorized identity activity.

## Collection and investigation
Opened Event Viewer on the Windows Server guest, selected Windows Logs > Security, filtered for Event ID 4724, and examined the latest event's General tab including the Subject and Target Account sections. Correlated the timestamp and accounts with the ADUC success confirmation.

| Evidence | Observed value |
|---|---|
| Event ID | 4724 |
| Log | Security |
| Source | Microsoft Windows security auditing |
| Task category | User Account Management |
| Logged time (VM display) | 12/22/2026 11:14:36 AM |
| Computer | OSD-DC01.osd.test |
| Actor / Subject | OSD\Administrator |
| Target | OSD\ejohnson |
| Keywords | Audit Success |
| Related ticket | HD-001 |
| Assessment | Authorized administrative activity in isolated lab |

The event confirms a successful reset, not a successful employee logon. Audit Success alone would not prove authorization in a real enterprise; the recorded change and approved request are needed. Earlier rejected reset was observed in ADUC, but a corresponding Audit Failure event was not established. Review effective account-management auditing before assuming failure coverage. Event 4720 investigation was proposed but not completed before session end.

## SOC response
No containment required for this authorized exercise. Document the evidence, preserve the log under normal retention, and hand off to the service desk for user sign-in validation. For an unexpected reset in a real environment, verify the actor's authority and ticket/change record, assess account risk and surrounding authentication or privilege-change events, then follow the organization's escalation policy.

## Evidence
[Redacted screen photo portfolio](../08-Evidence-Screenshots/Day-2-AD-IAM-SOC-Evidence.pdf), record 20.

## References
- [Microsoft Learn – Event 4724](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4724)
- [Microsoft Learn – Event 4723](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4723)
