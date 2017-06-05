### Address Mismatch
To list users with mismatched SIP and SMTP addresses, run the following:
```
Get-CsAdUser | Where-Object {($_.WindowsEmailAddress -and $_.SipAddress) -and ($_.WindowsEmailAddress -ne ($_.SipAddress -replace 'sip:',''))} | Select-Object DisplayName,WindowsEmailAddress,@{Expression={$_.sipaddress -replace 'sip:'};label='SipAddress'}
```
### adminCount greater than 0
To list users with an adminCount greater than 0, run the following:
```
Get-AdUser -Filter {adminCount -gt 0} -Properties adminCount -ResultSetSize $null | foreach {Get-CsUser $_.SamAccountName -ErrorAction SilentlyContinue} | Format-Table DisplayName,SipAddress
```
