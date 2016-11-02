#### cMDTBuildApplication
cMDTBuildApplication is a DscResource that enables import applications in MDT. Applications downloaded before with cMDTBuildPreReqs DscResource.

Available parameters:
* <b>[Ensure]</b> - Present/Absent
* <b>[Name]</b> - Application name
* <b>[Path]</b> - MDT path
* <b>[Enabled]</b> - True/False
* <b>[CommandLine]</b> - Install command line
* <b>[ApplicationSourcePath]</b> - Folder under $SourcePath
* <b>[PSDriveName]</b> - The PSDrive name for the MDT deployment share
* <b>[PSDrivePath]</b> - The physical path to the MDT deployment share

The DscResource will import applications according to the following principle:
* Verify status present or absent
* If present:
    * Verify if the application already exist in MDT
    * If the application does not exist the application will be imported
* If absent:
    * If application exist it will be removed

Desired State Configuration job example:
```sh
cMDTBuildApplication WMF5 {
    Ensure = "Present"
    Name = "Install - Windows Management Framework 5.0 - x64"
    Path = "\Applications\Core\Microsoft"
    CommandLine = "wusa.exe Win8.1AndW2K12R2-KB3134758-x64.msu /quiet /norestart"
    ApplicationSourcePath = "WMF50x64"
    Enabled = "True"
    PSDriveName = $PSDriveName
    PSDrivePath = $PSDrivePath
}
```
