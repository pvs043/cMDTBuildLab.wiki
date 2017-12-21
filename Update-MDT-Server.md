Before first update set the PowerShellGallery as trusted repository:
```powershell
Set-PSRepository -Name PSGallery -InstallationPolicy Trusted
```

* Remove current DSC configuration:
```powershell
Remove-DscConfigurationDocument -Stage Current
```
* Close deployment share MDTBuildLab at MDT console

* Update module from PowerShell Gallery:
```powershell
Update-Module -Name cMDTBuildLab -Verbose
```
* Uninstall old module versions:
```powershell
    $Latest = Get-InstalledModule
    foreach ($module in $Latest) {
        Get-InstalledModule $module.Name -AllVersions | ? {$_.Version -ne $module.Version} | Uninstall-Module -Verbose
    }
```
* Remove E:\MDTBuildLab folder
* Remove any **old versions** of prerequisites at E:\Source (ADK, SilverLight, etc). Follow up the [Version History](https://github.com/pvs043/cMDTBuildLab/wiki/Version-History) for actual changes
* Run [DSC configuration script](https://github.com/pvs043/cMDTBuildLab/wiki/Quick-Start) for build new MDT share
