You can use this module with a pull server, an SMB share or a local file repository. The following quick start example use a local file repository. We recommend that you create a Checkpoint/Snapshot of the test deployment server after the initial prerequisites and sourcefiles have been installed/copied.

## Prerequisites

cMDTBuildLab doesn't required full Active Directory infrastructure, but for easy build your images it will be much simpler.

Recommendations:
* Domain Controller: DC01 (Windows 2012 R2 or above)
* Windows Update Server (WSUS): WU01 (Windows 2012 R2 or above)

Requirements:
* Deployment server: MDT01 (Windows 2012 R2 + WMF 5.0 or Windows 2016)<br>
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

3. Install modules on the deployment server MDT01:<p>
   ```powershell
   install-module -Name xSmbShare
   install-module -Name cNtfsAccessControl
   install-module -Name cMDTBuildLab
   ```

4. Run Powershell ISE as Administrator and edit CustomizeIniFiles section at file<br>
   C:\Program Files\WindowsPowerShell\Modules\cMDTBuldLab\1.0.0\Examples\Deploy_MDT_Server_ConfigurationData.pd1<br>
   for your WSUS configuration:<br>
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

5. Open file<br>
   C:\Program Files\WindowsPowerShell\Modules\cMDTBuldLab\1.0.0\Examples\Deploy_MDT_Server.ps1

6. Press F5 to run the script. It will take approximately 1 hour (Depending on internet capacity and virtualization hardware). The server will reboot ones during this process.

7. Install [MDT 2013 Update 2](https://www.microsoft.com/en-us/download/details.aspx?id=50407) and [winReferenceFactory](https://www.powershellgallery.com/packages/winReferenceFactory) Powershell module on Hyper-V host.

8. Edit winReferenceFactory.xml for your settings.

9. In MDT console copy needed for build Task Sequences to REF subfolder.

10. Run **New-AutoGenRefImages** command for start build process.

You will be able to find the reference images in \\\MDTServer\MDTBuildLab$\Captures share.
