#### cMDTBuildDirectory
cMDTBuildDirectory is a DscResource that enables management of folder structures with lifecycle management for MDT. These folders can be managed from a pull server according to Desired State Configuration principles.

Available parameters:
* <b>[Ensure]</b> - Present/Absent
* <b>[Name]</b> - Name of folder
* <b>[Path]</b> - MDT path
* <b>[PSDriveName]</b> - The PSDrive name for the MDT deployment share
* <b>[PSDrivePath]</b> - The physical path to the MDT deployment share

The DscResource will manage MDT folders according to the following principle:
* Verify status present or absent
* If present:
    * Check if defined folder exists in MDT
    * If the folder does not exist the folder will be created
* If absent:
    * The folder will be removed

Desired State Configuration job example:
```sh
cMDTBuildDirectory Windows10 {
    Ensure = "Present"
    Name = "Windows 10"
    Path = "DS001:\Operating Systems"
    PSDriveName = $PSDriveName
    PSDrivePath = $PSDrivePath
}
```
