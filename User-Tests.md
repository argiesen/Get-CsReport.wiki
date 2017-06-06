### Address Mismatch
To list users whose SIP address does not matched their primary SMTP address, run the following:
```
Get-CsAdUser | Where-Object {($_.WindowsEmailAddress -and $_.SipAddress) -and ($_.WindowsEmailAddress -ne ($_.SipAddress -replace 'sip:',''))} | Select-Object DisplayName,WindowsEmailAddress,@{Expression={$_.sipaddress -replace 'sip:'};label='SipAddress'}
```

### AD Disabled
To list users that are enabled for Skype4B, but disabled in Active Directory, run the following:
```
Get-CsAdUser -ResultSize Unlimited | Where-Object {$_.UserAccountControl -match "AccountDisabled" -and $_.Enabled -eq $true} | Select-Object Name,Enabled,SipAddress
```

### adminCount greater than 0
adminCount is a AD user property that gets set to 1 by AdminSDHolder when a user is a member of a privileged AD group. This process includes disabling security inheritance on the user which results in modifications from the Skype4B Control Panel failing with an "access denied". See [here](http://windowsitpro.com/active-directory/advanced-active-directory-security) for more information about this process.

To list users with an adminCount greater than 0, run the following:
```
Get-AdUser -Filter {adminCount -gt 0} -Properties adminCount -ResultSetSize $null | foreach {Get-CsUser $_.SamAccountName -ErrorAction SilentlyContinue} | Format-Table DisplayName,SipAddress
```
