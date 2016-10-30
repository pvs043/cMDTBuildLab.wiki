### v0.7.0
 * Remove plaint text password from configuration
 * Download Windows 7 SP1 Convenience Rollup and Cumulative Update for Windows 10 with cMDTBuildPrereqs DSC resource
 * Add Download_MDT_Prereqs script for preparation of the MDT server which is switched-off from the Internet
 * The list of prerequisites is taken out in a separate script cMDTBuildLabPrereqs.ps1
 * Offline install Windows Update Client for Windows 7 (March 2016) - [KB3138612](https://support.microsoft.com/en-us/kb/3138612)
 * Update Documentation

### v0.6.0
 * Implemented oflline remove Windows 8.1/10 default applications
 * Remove .NET Framework 3.5 dependency
 * Fix bug with Configure Keyboard Toggle
 * Add Telnet client for Windows 2016
 * Add Configure Firewall Rules Application
 * Prompt password for MDTLocalAccount at configuration

### v0.5.0
* Update CleanupBeforeSysprep script
* Add cMDTBuildPackage resource
* Update to xSmbShare 2.0.0.0
* Update Windows 2016 TP5 to Windows 2016
* Update Packages version for Windows 10 and Windows 2016 (October 2016)
* Rewrite cMDTBuildUpdateBootImage DSC resource

### v0.4.0
* Fix example script to use with Pull server
* Bugfix: used devcon.exe 2002 (it's work)
* Disable windows autoupdate feature for updates with WSUS
* Change access rights to MDTBuildLab$ share to Everyone

### v0.3.0
* Update Silverlight to 5.1.50709.0
* Update source files to Windows EOL (CRLF)

### v0.2.0
* Add Suspend step for TS
* Add support for APP-V 5.1 (Windows 7 / 8.1)

### v0.1.0
* Finish redesign from original cMDT module
