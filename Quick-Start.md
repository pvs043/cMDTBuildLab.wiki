You can use this module with a pull server, an SMB share or a local file repository. The following quick start example use a local file repository. We recommend that you create a Checkpoint/Snapshot of the test deployment server after the initial prerequisites and sourcefiles have been installed/copied.

## Prerequisites

cMDTBuildLab doesn't required full Active Directory infrastructure, but for easy build your images it will be much simpler.

Recommendations:
* Domain Controller: DC01 (Windows 2012 R2 or above)
* Windows Update Server (WSUS): WU01 (Windows 2012 R2 or above)

Requirements:
* Deployment server: MDT01 (Windows 2012 R2 + WMF 5.1 or Windows 2016/2019)<br>
    Disk C: - System<br>
    Disk E: - DATA<br>
    (Disk D: is used for Temp in Azure or Virtual DVD for on-premise deploy)
* Hyper-V Host: HV01 (Windows 2012 R2 or above)
* Original media (ISO) images:<br>
    Windows 7 with SP1 (April 2011)<br>
    Windows 8.1 (November 2014)<br>
    Windows 2012 R2 (November 2014)<br>
    Windows 10 Version 1803 (April 2018)<br>
    Windows 2016 (February 2018)<br>
    Windows 2019 (November 2018)

## Deploy

1. Install modules on the deployment server MDT01:<p>
   ```powershell
   install-module -Name cMDTBuildLab
   ```
   (modules xSmbShare and cNtfsAccessControl will be installed automatically)

2. Create a source directory E:\Source on MDT server. If you use another driveletter and path you need to edit the configuration file (Deploy/Deploy_MDT_Server_ConfigurationData.psd1)

3. Use Deploy/Import-ISO.ps1 script for automation<br>
   -or-<br>
   Create subfolders under "E:\Source" and copy content from official Windows ISO to it:
   * Windows7x86
   * Windows7x64
   * Windows81x86 (optional)
   * Windows81x64 (optional)
   * Windows10x86
   * Windows10x64
   * Windows2012R2 (optional)
   * Windows2016
   * Windows2019<br><br>
   _Note: this is a full set of Windows images. If you want to build part of them, copy only needed._

4. There are two Example deploy configurations:
   * "Deploy/Deploy_MDT_Server_ConfigurationData_Lite.psd1" for build only Windows 10 x86 Evaluation Edition
   * "Deploy/Deploy_MDT_Server_ConfigurationData.psd1" for build full set of images (Windows 7 / 8.1 / 10 Enterprise Edition and Windows 2012 R2 / Windows 2016 Standard Edition / Windows Server 1803 Datacenter Edition)

   Edit script<br>
   C:\Program Files\WindowsPowerShell\Modules\cMDTBuldLab\\_version_\Deploy\Deploy_MDT_Server.ps1:
   ```powershell
   #Get configuration data
   #$ConfigurationData = Invoke-Expression (Get-Content -Path "$PSScriptRoot\Deploy_MDT_Server_ConfigurationData_Lite.psd1" -Raw) # Only Windows 10 x86 Evaluation
   $ConfigurationData = Invoke-Expression (Get-Content -Path "$PSScriptRoot\Deploy_MDT_Server_ConfigurationData.psd1" -Raw)       # Full
   ```

   If needed, change **OSName** at Task Sequence configuration:
   ```powershell
        #Task sqeuences; are dependent on imported Operating system and Applications in MDT
        TaskSequences   = @(
            @{
                Name     = "Windows 10 x86"
                Path     = "Windows 10"
                OSName   = "Windows 10\Windows 10 Enterprise Evaluation in Windows 10 x86 install.wim"
   ```

5. Run Powershell ISE as Administrator and edit CustomizeIniFiles section at file<br>
   C:\Program Files\WindowsPowerShell\Modules\cMDTBuldLab\\_version_\Deploy\Deploy_MDT_Server_ConfigurationData.psd1<br>
   for your WSUS configuration:

   ``` cmd
   CustomizeIniFiles  = @(
       @{  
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

6. Open file<br>
   C:\Program Files\WindowsPowerShell\Modules\cMDTBuldLab\\_version_\Deploy\Deploy_MDT_Server.ps1<br>
   **Create Checkpoint for your MDT Server virtual machine.**

7. Press F5 to run the script, enter password for local MDT account. The install process will take approximately one hour (depending on internet capacity and virtualization hardware). The server will reboot ones during installing.

   You will be able to see results of installing, having executed the command
      ```powershell
      Get-DscConfigurationStatus -All
      ```

8. Check and enable WinRM on Hyper-V host:
   ``` cmd
   winrm quickconfig
   ```

9. Open file<br>
   C:\Program Files\WindowsPowerShell\Modules\cMDTBuldLab\\_version_\Deploy\ImageFactoryV3.xml<br>
   and edit your Hyper-V host settings.

10. In MDT console copy needed for build Task Sequences to REF subfolder.

11. Run script<br>
   C:\Program Files\WindowsPowerShell\Modules\cMDTBuldLab\\_version_\Deploy\ImageFactoryV3-Build.ps1<br>
   for start build process. You can see job status with command:
      ```powershell
      Get-Job
      ```
      After all jobs will be completed, you may see results:
      ```powershell
      Get-Job | Receive-Job
      ```


You will be able to find the reference images in \\\MDT01\MDTBuildLab$\Captures share.
