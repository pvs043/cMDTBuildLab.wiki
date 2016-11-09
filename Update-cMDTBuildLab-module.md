## Update cMDTBuildLab module on MDT server
* Download new version from PowerShell Gallery:
``` powershell
Update cMDTBuildLab module -Verbose -Force
```
* Check list of installed modules at your MDT server:
``` powershell
Get-Module -Name cMDTBuildLab -ListAvailable
    Directory: C:\Program Files\WindowsPowerShell\Modules
ModuleType Version    Name          ExportedCommands                                                        
---------- -------    ----          ----------------                                                        
Script     0.7.2      cMDTBuildLab  {Import-MicrosoftDeploymentToolkitModule, Invoke-ExpandArchive, Invok...
Script     0.7.0      cMDTBuildLab  {Import-MicrosoftDeploymentToolkitModule, Invoke-ExpandArchive, Invok...
```
* Uninstall old version(s):

