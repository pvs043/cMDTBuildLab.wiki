On the server WU01 configure synchronization for required classes and product updates:

1. Classes:
    * Critical Updates
    * Definition Updates
    * Feature Packs
    * Security Updates
    * Service Packs
    * Tools
    * Update Rollups
    * Updates
    * Upgrades (optional)

2. Products:
    * Develeper Tools, Runtimes, and Redistributables (all sections)
    * Windows 10
    * Windows 7
    * Windows 8.1
    * Windows Server 2012 R2
    * Windows Server 2016

3. Import [KB2775511](http://www.catalog.update.microsoft.com/Search.aspx?q=KB2775511) for Windows 7 x64/x86 to WSUS.

If you have amount of disk space, add Automatic Approvals Rule with above classes and products, approve it to All Computers.

Another way: deploy clean (from ISO) Windows Virtual Machines at your infrastructure, connect it to WSUS server and run this script at WSUS server:
``` powershell
  $updatesNeeded = Get-WsusUpdate -Classification All -Approval Unapproved -Status FailedOrNeeded
  $updatesNeeded | Approve-WsusUpdate -Action Install -TargetGroupName "All Computers”
```
This will be download and approve only needed actual updates.

_Note:_ before start the script decline from WSUS console Windows Internet Explorer 9 for Windows 7 (x86/x64), then download manually and accept the Licence Agreement for Internet Explorer 11 and [Windows Malicious Software Removal Tool](https://support.microsoft.com/en-us/kb/890830).
