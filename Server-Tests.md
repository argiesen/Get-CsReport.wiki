### CMS replication not up-to-date
Central Management Store (CMS) replication is critical to the health of your environment. The CMS contains your topology, configurations, and policies. For more information about the CMS see [these](http://lyncdude.com/2014/09/26/simple-understanding-of-lync-cms/index.html) [articles](http://masteringlync.com/2016/02/24/cms-changes-in-skype-for-business-2015/).

For Edge servers failing to replicate, see [Troubleshooting Lync Edge Server Replication](http://www.gecko-studio.co.uk/troubleshooting-lync-edge-server-replication/). For all other server types, see [Troubleshooting CMS Replication](https://ocsguy.com/2011/09/07/troubleshooting-cms-replication/).

### Sockets equal to cores/Cores less than 4
Each Skype for Business Server has a local SQL Express instance. Due to [limitations](https://msdn.microsoft.com/en-us/library/ms143760(v=sql.120).aspx) in SQL Express there are important considerations regarding CPU configuration in a virtual environment. SQL Express is limited to the lesser of 1 sockets or 4 cores, as such the CPU configuration should leverage cores per socket to achieve a minimum of 4 cores available to SQL Express.

The documentation below is from VMware, but neither this issue or the guidance to address it is specific to VMware.

![Source: Virtual Machine vCPU and vNUMA Rightsizing – Rules of Thumb](http://blogs.vmware.com/performance/files/2017/03/2x10-vNUMA.png)

**Additional resources:**
* [Setting the number of cores per CPU in a virtual machine](https://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=1010184)
* [Virtual Machine vCPU and vNUMA Rightsizing – Rules of Thumb](https://blogs.vmware.com/performance/2017/03/virtual-machine-vcpu-and-vnuma-rightsizing-rules-of-thumb.html)
* [Virtualizing Microsoft Skype for Business Server on VMware vSphere](http://www.vmware.com/content/dam/digitalmarketing/vmware/en/pdf/solutions/business-critical-apps/exchange/vmware-skype-for-business-on-vmware-vsphere-best-practices-guide.pdf)