#### cMDTBuildPreReqs
cMDTBuildPreReqs is a DscResource that enables download of prerequisites for MDT server deployment. Prerequisites can be defined and managed from a pull server according to Desired State Configuration principles.

Available parameters:
* <b>[Ensure]</b> - Present/Absent
* <b>[DownloadPath]</b> - Download path for binaries
* <b>[LTSBOnly]</b> - Yes/No (default: No). Use Yes for download only Windows 10 1607 LTSB prereqs

The DscResource will import applications according to the following principle:
* Check if prerequisites exist in the DownloadPath
* If they do not exist the prerequisites will be downloaded over the internet from Microsoft directly

Desired State Configuration job example:
```sh
cMDTBuildPreReqs MDTPreReqs {
    Ensure = "Present"            
    DownloadPath = "$SourcePath"
}
```
