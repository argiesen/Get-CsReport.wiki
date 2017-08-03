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