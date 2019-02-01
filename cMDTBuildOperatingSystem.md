#### cMDTBuildOperatingSystem
cMDTBuildOperatingSystem is a DscResource that import of Operating Systems source files in MDT.

Available parameters:
* <b>[Ensure]</b> - Present/Absent
* <b>[Name]</b> - Name
* <b>[Path]</b> - MDT path
* <b>[SourcePath]</b> - Source path to content of Windows ISO distribution
* <b>[CustomImage]</b> - $false/$true. If true, import latest wim from [SourcePath]
* <b>[PSDriveName]</b> - The PSDrive name for the MDT deployment share
* <b>[PSDrivePath]</b> - The physical path to the MDT deployment share

The DscResource will import Operating Systems according to the following principle:
* Verify status present or absent
* If present:
    * Verify if the Operating System already exist in MDT
	* If OS not exist, import from SourcePath
* If absent:
    * The operating system will be removed

Desired State Configuration job example:
```sh
cMDTBuildOperatingSystem Win10x64 {
    Ensure = "Present"
    Name = "Windows 10 x64"
    Path = "Windows 10"
    SourcePath = "$SourcePath\Windows10x64"
    PSDriveName = $PSDriveName
    PSDrivePath = $PSDrivePath
}
```
