* Remove current DSC configuration:
```powershell
Remove-DscConfigurationDocument -Stage Current
```
* Close deployment share MDTBuildLab at MDT console

* Download new module version from PowerShell Gallery:
```powershell
Update-Module -Name cMDTBuildLab -Verbose
```
* Check list of installed modules at your MDT server:
```powershell
Get-Module -Name cMDTBuildLab -ListAvailable
    Directory: C:\Program Files\WindowsPowerShell\Modules
ModuleType Version    Name          ExportedCommands
---------- -------    ----          ----------------
Script     0.7.2      cMDTBuildLab  {Import-MicrosoftDeploymentToolkitModule, ...
Script     0.7.0      cMDTBuildLab  {Import-MicrosoftDeploymentToolkitModule, ...
```
* Uninstall old version(s):
```powershell
Uninstall-Module -Name cMDTBuildLab -RequiredVersion 0.7.0
```
* Remove E:\MDTBuildLab folder
* Remove any **old versions** of prerequisites at E:\Source (CU for Windows 10, SilverLight, etc). Follow up the [Version History](https://github.com/pvs043/cMDTBuildLab/wiki/Version-History) for actual changes
* Run DSC configuration script for build updated MDT share
