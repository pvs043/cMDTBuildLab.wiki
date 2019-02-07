#### cMDTBuildUpdateBootImage
cMDTBuildUpdateBootImage is a DscResource that enables creation and management of boot images with lifecycle management for MDT.

Available parameters:
* <b>[Version]</b> - Version number
* <b>[PSDeploymentShare]</b> - Name of MDT drive
* <b>[PSDrivePath]</b> - MDT path
* <b>[ExtraDirectory]</b> - Extra Directory to add in WinPE
* <b>[BackgroundFile]</b> - WinPE Background picture
* <b>[LiteTouchWIMDescription]</b> - WinPE image description
* <b>[CreateISOx64]</b> - Enable Boot-x64 ISO. Default is false

The DscResource will import applications according to the following principle:
* Verify if the boot image exist in MDT, and if determine version
* If the boot image does not exist or version number do not match a boot image will be created

Desired State Configuration job example:
```sh
cMDTBuildUpdateBootImage updateBootImage {
    Version = "1.0"
    PSDeploymentShare = $PSDriveName
    PsDrivePath = $PSDrivePath
    ExtraDirectory = "Extra"
    BackgroundFile = "%INSTALLDIR%\Samples\Background.bmp"
    LiteTouchWIMDescription = "MDT Build Lab"
}
```
