#### cMDTBuildCustomize
cMDTBuildCustomize is a DscResource that enables management of custom settings, additional folders and scripts with lifecycle management for MDT.

Available parameters with example:
* <b>[Ensure]</b> - Present/Absent
* <b>[Name]</b> - Name of zip archive or script
* <b>[Path]</b> - MDT path
* <b>[SourcePath]</b> - Folder under $SourcePath
* <b>[TargetPath]</b> - Folder under MDT path
* <b>[TestFiles]</b> - File names into zip archive

The DscResource will import custom settings files and directories according to the following principle:
* Verify status present or absent
* If present:
    * Extract files from zip archive to MDT folder

Desired State Configuration job example:
```sh
cMDTBuildCustomize ExtraFiles {
    Ensure = "Present"
    Name = "PEExtraFiles"
    Path = $PSDrivePath
    SourcePath = "$($SourcePath)\ExtraFiles"
	TestFiles = @("Script1.vbs", "Script2.vbs")
}
```
