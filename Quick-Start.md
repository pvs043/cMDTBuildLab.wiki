# Quick Start

You can use this module with a pull server, an SMB share or a local file repository. The following quick start example use a local file repository. We recommend that you create a Checkpoint/Snapshot of the test deployment server after the initial prerequisites and sourcefiles have been installed/copied.

## Prerequisites

cMDTBuildLab doesn't required full Active Directory infrastructure, but if you want easy create/update/build your images, with it build process will be much simpler.

Recommendations:
* Domain Controller: DC01 (Windows 2012 R2 or above)
* Windows Update Server (WSUS): WU01 (Windows 2012 R2 or above)

Requirements:
* Deployment server: MDT01 (Windows 2012 R2 or above)<br>
    Disk C: - System<br>
    Disk E: - DATA<br>
    (Disk D: is used for Temp in Azure or Virtual DVD for on-premise deploy)
* Hyper-V Host: HV01 (Windows 2012 R2 or above)

## Copy sources

1. Create a source directory (E:\Source). If you use another driveletter and path you need to edit the configuration file (Deploy_MDT_Server_ConfigurationData.psd1)

2. Create subfolders under "E:\Source" and copy content from official Windows ISO to it:
   * Windows7x86
   * Windows7x64
   * Windows81x86
   * Windows81x64
   * Windows10x86
   * Windows10x64
   * Windows2012R2
   * Windows2016

3. Download updates:
   * [Windows 7 SP1 convenience rollup] (https://blogs.technet.microsoft.com/windowsitpro/2016/05/17/simplifying-updates-for-windows-7-and-8-1/): [KB3020369 x64/x86] (http://catalog.update.microsoft.com/v7/site/Search.aspx?q=3020369) and [KB3125574 x64/x86] (http://catalog.update.microsoft.com/v7/site/Search.aspx?q=3125574).
   * [Cumulative update for Windows 10 Version 1607 and Windows Server 2016: October 11, 2016] (https://support.microsoft.com/en-us/kb/3194798): [KB3194798 x64/x86] (http://catalog.update.microsoft.com/v7/site/Search.aspx?q=KB3194798).

4. Copy this updates to subfolders under E:\Source:
   * Update for Windows 7 (KB3020369)
   * Update for Windows 7 (KB3125574)
   * Update for Windows 7 for x64-based Systems (KB3020369)
   * Update for Windows 7 for x64-based Systems (KB3125574)
   * Cumulative Update for Windows 10 Version 1607 (KB3194798)
   * Cumulative Update for Windows 10 Version 1607 for x64-based Systems (KB3194798)

5. Install modules on the deployment server MDT01:<p>
   ```powershell
   install-module -Name xSmbShare
   install-module -Name cNtfsAccessControl
   install-module -Name cMDTBuildLab
   ```

6. Run Powershell ISE as Administrator and edit CustomizeIniFiles section at file<br>
   C:\Program Files\WindowsPowerShell\Modules\cMDTBuldLab\1.0.0\Examples\Deploy_MDT_Server_ConfigurationData.pd1:<br>
   ``` cmd
   CustomizeIniFiles  = @(
       @{  
           Ensure               = "Present"
           Name                 = "CustomSettingsIni"
           Path                 = "\Control\CustomSettings.ini"
           Company              = "My Build Lab"
           TimeZoneName         = "Ekaterinburg Standard Time"
           WSUSServer           = "http://WU01.build.lab:8530"
           UserLocale           = "ru-RU"
           KeyboardLocale       = "en-US;ru-RU"
       }
   )
   ```

7. Open file<br>
   C:\Program Files\WindowsPowerShell\Modules\cMDTBuldLab\1.0.0\Examples\Deploy_MDT_Server.ps1

8. Press F5 to run the script. It will take approximately 40 min (Depending on internet capacity and virtualization hardware). The server will reboot ones during this process.

