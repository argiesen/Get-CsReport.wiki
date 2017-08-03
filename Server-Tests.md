### CMS replica not up-to-date
**Note:** Trusted applications are not included in the CMS replication check.

Central Management Store (CMS) replication is critical to the health of your environment. The CMS contains your topology, configurations, and policies. For more information about the CMS see [these](http://lyncdude.com/2014/09/26/simple-understanding-of-lync-cms/index.html) [articles](http://masteringlync.com/2016/02/24/cms-changes-in-skype-for-business-2015/).

See [Troubleshooting Lync Edge Server Replication](http://www.gecko-studio.co.uk/troubleshooting-lync-edge-server-replication/) and [Troubleshooting CMS Replication](https://ocsguy.com/2011/09/07/troubleshooting-cms-replication/).

### Sockets equal to cores/Cores less than 4
Each Skype for Business Server has a local SQL Express instance. Due to [limitations](https://msdn.microsoft.com/en-us/library/ms143760(v=sql.120).aspx) in SQL Express there are important considerations regarding CPU configuration in a virtual environment. SQL Express is limited to the lesser of 1 sockets or 4 cores, as such the CPU configuration should leverage cores per socket to achieve a minimum of 4 cores available to SQL Express.

The documentation below is from VMware, but neither this issue or the guidance to address it is specific to VMware.

![Source: Virtual Machine vCPU and vNUMA Rightsizing – Rules of Thumb](http://blogs.vmware.com/performance/files/2017/03/2x10-vNUMA.png)

**Additional resources:**
* [Setting the number of cores per CPU in a virtual machine](https://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=1010184)
* [Virtual Machine vCPU and vNUMA Rightsizing – Rules of Thumb](https://blogs.vmware.com/performance/2017/03/virtual-machine-vcpu-and-vnuma-rightsizing-rules-of-thumb.html)
* [Virtualizing Microsoft Skype for Business Server on VMware vSphere](http://www.vmware.com/content/dam/digitalmarketing/vmware/en/pdf/solutions/business-critical-apps/exchange/vmware-skype-for-business-on-vmware-vsphere-best-practices-guide.pdf)

### adminCount greater than 0
adminCount is an AD attribute that gets set to 1 by AdminSDHolder when a computer is a member of a privileged AD group. This process includes disabling security inheritance on the computer which can result in configuration changes not being applied to Skype4B servers failing with an "access denied".

See [here](http://windowsitpro.com/active-directory/advanced-active-directory-security) for more information about this process.

To list Skype4B servers with an adminCount greater than 0, run the following:
```
Get-ADComputer -Filter {adminCount -gt 0} -Properties adminCount | Format-Table DNSHostName,Enabled,DistinguishedName,adminCount
```

To resolve remove these computers from the privileged AD group(s) and clear the adminCount attribute on each object.

### Non-root certificates in Trusted Root Certificate Store
Having non-root CA certificates in the Trusted Root Certificate Store on Windows Server 2012 or 2012 R2 will cause the Lync Server 2013 and Skype for Business Server 2015 Front-End service to fail to start. See [KB2795828](https://support.microsoft.com/en-us/kb/2795828) for more information.

To list non-root certificates in the Trusted Root Certificate Store, run the following:
```
Get-ChildItem cert:\LocalMachine\root -Recurse | Where-Object {$_.Issuer -ne $_.Subject} | Select-Object Issuer, Subject, Thumbprint | Format-List
```

### Duplicates in Trusted Root Certificate Store
Duplicate root certificates can cause issues with establishing the correct certificate chain.

To list duplicate certificates in the Trusted Root Certificate Store, run the following:
```
Get-ChildItem cert:\LocalMachine\root | Group-Object -Property Thumbprint | Where-Object {$_.Count -gt 1} | Select-Object -ExpandProperty Group | Select-Object FriendlyName, Issuer, Subject, Thumbprint | Format-List
```

### More than 100 certificates in Trusted Root Certificate Store
When more than 100 certificates are in the Trusted Root Certificate Store this can cause TLS negotiation to fail due to a size limitation in SChannel of 16KB.

```
Get-ChildItem cert:\LocalMachine\root | Measure-Object
```

**Additional resources:**
* [LyncMD: Troubleshooting Lync Server 2010 when a Remote Sign-In Fails Due to Certificate-Related Issues](https://blogs.technet.microsoft.com/nexthop/2013/05/23/lyncmd-troubleshooting-lync-server-2010-when-a-remote-sign-in-fails-due-to-certificate-related-issues/)
* [Failed TLS connection between unified communications peers generates an Schannel warning](https://support.microsoft.com/en-us/help/2464556/failed-tls-connection-between-unified-communications-peers-generates-a)
* [SSL/TLS communication problems after you install KB 931125](https://support.microsoft.com/en-us/help/2801679/ssl-tls-communication-problems-after-you-install-kb-931125)

### Duplicate Friendly Name
It is a requirement for Lync Server and Skype for Business Server that each certificate in the computer store have a unique friendly name. See the certificate requirements for [2013](https://technet.microsoft.com/en-us/library/gg398094(v=ocs.15).aspx) and [2015](https://technet.microsoft.com/en-us/library/dn933910.aspx#Anchor_2).

To list certificates with duplicate friendly names, run the following:
```
Get-Childitem cert:\LocalMachine\my | Group-Object -Property FriendlyName | Where-Object {$_.Count -gt 1} | Select-Object -ExpandProperty Group | Select-Object FriendlyName, Issuer, Subject, Thumbprint | Format-List
```