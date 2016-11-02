#### cMDTBuildPackage
cMDTBuildPackage is a DscResource that enables import packages in MDT. Packages must be placed into source directory.

Available parameters:
* <b>[Ensure]</b> - Present/Absent
* <b>[Name]</b> - Package name
* <b>[Path]</b> - MDT path
* <b>[PackageSourcePath]</b> - Folder under $SourcePath
* <b>[PSDriveName]</b> - The PSDrive name for the MDT deployment share
* <b>[PSDrivePath]</b> - The physical path to the MDT deployment share

The DscResource will import applications according to the following principle:
* Verify status present or absent
* If present:
    * Verify if the package already exist in MDT
    * If the package does not exist the package will be imported
* If absent:
    * If package exist it will be removed

Desired State Configuration job example:
```sh
cMDTBuildPackage KB3125574_x64 {
    Ensure = "Present"
    Name = "Package_for_KB3125574 neutral amd64 6.1.4.4"
    Path = "Packages\Windows 7"
    PackageSourcePath = "Update for Windows 7 for x64-based Systems (KB3125574)"
    PSDriveName = $PSDriveName
    PSDrivePath = $PSDrivePath
}
```
