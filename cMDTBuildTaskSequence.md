#### cMDTBuildTaskSequence
cMDTBuildTaskSequence is a DscResource that enables management of Task Sequences with lifecycle management for MDT.

Available parameters:
* <b>[Ensure]</b> - Present/Absent
* <b>[Name]</b> - Name of Task Sequence
* <b>[Path]</b> - MDT folder for Task Sequence
* <b>[OSName]</b> - MDT path and name for OS image, imported with cMDTBuildOperatingSystem resource
* <b>[Template]</b> - Client.xml / Server.xml
* <b>[Comments]</b> - Optional comments
* <b>[ID]</b> - Task Sequence ID
* <b>[Owner]</b> - Optional Owner name
* <b>[OrgName]</b> - Organization Name of Windows Reference Image
* <b>[PSDriveName]</b> - The PSDrive name for the MDT deployment share
* <b>[PSDrivePath]</b> - The physical path to the MDT deployment share

The DscResource will create Task Sequences according to the following principle:
* Verify status present or absent
* If present:
    * Check if Task Sequence exist in the MDT path
    * If it does not exist the Task Sequence will be created
* If absent:
    * The Task Sequence will be removed

Note: The Operating System must exist in the OSName path for the Task Sequence to be created correctly.

Desired State Configuration job example:
```sh
cMDTBuildTaskSequence Win10x64 {
    Ensure      = "Present"
    Name        = "Windows 10 x64"
    Path        = "Windows 10"
    OSName      = "Windows 10\Windows 10 Enterprise in Windows 10 x64 install.wim"
    OrgName     = "BuildLab"
	Template    = "Client.xml"
    ID          = "REFW10X64-001"
    PSDriveName = $PSDriveName
    PSDrivePath = $PSDrivePath
}
```
