# KB-001 — How to Reset an Active Directory Password and Verify It

**Category:** IT Support / Active Directory  
**Related ticket:** HD-003

I put this guide together after working through a password reset that initially failed. This is the procedure I would follow again in my lab if I ran into the same issue.

### Before starting

Make sure the user's identity has been verified according to the organization's procedures and that you are authorized to reset the account. Use delegated help desk access where available. Don't ask for the user's old password, put passwords in tickets or screenshots, or disable a policy just to get a reset to go through.

The following commands use generic account input rather than my actual lab credentials or login names.

### 1. Check the user's account and password policy

On an authorized administrative workstation or domain controller:

```powershell
$user = Read-Host "Authorized target account"
Get-ADUser $user -Properties PasswordLastSet,LockedOut |
    Select-Object Enabled,LockedOut,PasswordLastSet
Get-ADDefaultDomainPasswordPolicy
Get-ADUserResultantPasswordPolicy -Identity $user
```

The first command gets the target account locally. Check whether it is enabled and whether it is locked. The remaining queries let you review the domain password rules and determine whether a separate fine-grained policy applies. If the last query successfully returns nothing, the default policy applies. If it gives an error, investigate the error first.

If the account is disabled or locked, follow the authorized recovery procedure rather than changing account status automatically.

### 2. Reset the password

```powershell
$pw = Read-Host "New temporary password" -AsSecureString
try {
    Set-ADAccountPassword -Identity $user -Reset -NewPassword $pw -ErrorAction Stop
} finally {
    Remove-Variable pw -ErrorAction SilentlyContinue
}
```

Choose a unique temporary password that meets the policy. This keeps the password out of the command text. Deliver it through the approved secure method.

If the reset fails with error 1325, recheck the applicable requirements. Don't assume the error identifies the exact rule that was violated. Escalate if compliant passwords continue to be rejected.

### 3. Verify the reset and require a password change

Only move on if the reset succeeds.

```powershell
Get-ADUser $user -Properties PasswordLastSet,LockedOut |
    Select-Object Enabled,LockedOut,PasswordLastSet
Set-ADUser -Identity $user -ChangePasswordAtLogon $true
```

Check the password update time before setting the next-logon password change. This procedure is for regular interactive employee accounts, not service accounts or accounts with special credential requirements.

### 4. Test the user's sign-in

Have the user sign in and change their temporary password. In my lab I also used these commands in the employee session to check the user and workstation:

```cmd
whoami
hostname
```

Confirm the right account and workstation. Leave the actual returned identifiers out of public evidence.

### 5. Verify the security logs

On the domain controller, look for Events 4724 and 4723.

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Security"
    Id = 4724,4723
    StartTime = (Get-Date).Date
} | Format-List TimeCreated,Id,KeywordsDisplayNames,Message
```

On the workstation, use an authorized administrator session to check Event 4624.

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Security"
    Id = 4624
    StartTime = (Get-Date).Date
} | Format-List TimeCreated,Id,Message
```

Check the correct account locally and narrow the date/time window if there are too many results. If events are missing, verify the computer, filter, time and auditing settings. Don't change audit policy without permission.

| Event ID | What to look for |
|---|---|
| 4724 | Password reset attempt — check Audit Success |
| 4723 | Password change attempt — check Audit Success |
| 4624 | Successful logon — check the target account and logon type |

For Event 4624, Type 2 is an interactive login and Type 7 is an unlock. They are not the same thing.

### When to close the ticket

The user can sign in, the required password change has been verified, and the account status and audit logs support the resolution. Record what worked and anything you weren't able to confirm. Never include passwords or raw identifying event data in public documentation.
