### Address Mismatch
By default, a mismatch between a users SIP and SMTP addresses will cause Outlook integration to not function. 

[SIP Address Doesn’t Match Email Address](https://ucgeek.co/2014/03/sip-address-doesnt-match-email-address/)

To list users whose SIP address does not matched their primary SMTP address, run the following:
```
Get-CsAdUser | Where-Object {($_.WindowsEmailAddress -and $_.SipAddress) -and ($_.WindowsEmailAddress -ne ($_.SipAddress -replace 'sip:',''))} | Select-Object DisplayName,WindowsEmailAddress,@{Expression={$_.sipaddress -replace 'sip:'};label='SipAddress'}
```
Resolve the issue by disabling the Email Comparison Check:
```
Set-CsClientPolicy -DisableEmailComparisonCheck $true
```

### AD Disabled
See [Revoke Lync Client Certificates – Why should you do it AND what to watch out for](https://ucryan.com/2015/06/26/revoke-lync-client-certificates-why-should-you-do-it-and-what-to-watch-out-for/).

To list users that are enabled for Skype4B, but disabled in Active Directory, run the following:
```
Get-CsAdUser -ResultSize Unlimited | Where-Object {$_.UserAccountControl -match "AccountDisabled" -and $_.Enabled -eq $true} | Select-Object Name,Enabled,SipAddress
```

### adminCount greater than 0
adminCount is an AD attribute that gets set to 1 by AdminSDHolder when a group or user is a member of a privileged AD group. This process includes disabling security inheritance on the group/user. This results in modifications to a user from the Skype4B Control Panel failing with an "access denied". Security inheritance being disabled on Skype4B admin groups can result in larger problems within the environment.

See [here](http://windowsitpro.com/active-directory/advanced-active-directory-security) for more information about this process.

To list Skype4B users with an adminCount greater than 0, run the following:
```
Get-AdUser -Filter {adminCount -gt 0} -Properties adminCount -ResultSetSize $null | foreach {Get-CsUser $_.SamAccountName -ErrorAction SilentlyContinue} | Format-Table DisplayName,SipAddress
```
To list Skype4B groups with adminCount greater than 0, run the following:
```
Get-ADGroup -Filter {adminCount -gt 0} -Properties adminCount -ResultSetSize $null | where Name -match "^CS|^RTC"
```

To resolve remove these groups and users from the privileged AD group(s) and clear the adminCount attribute on each object.