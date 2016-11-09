* Download new version from PowerShell Gallery:<br>
``` powershell
Update-Module -Name cMDTBuildLab -Verbose
```
* Check list of installed modules at your MDT server:<br>
``` powershell
Get-Module -Name cMDTBuildLab -ListAvailable
    Directory: C:\Program Files\WindowsPowerShell\Modules
ModuleType Version    Name          ExportedCommands
---------- -------    ----          ----------------
Script     0.7.2      cMDTBuildLab  {Import-MicrosoftDeploymentToolkitModule, ...
Script     0.7.0      cMDTBuildLab  {Import-MicrosoftDeploymentToolkitModule, ...
```
* Uninstall old version(s):<br>
``` powershell
Uninstall-Module -Name cMDTBuildLab -RequiredVersion 0.7.0
```

