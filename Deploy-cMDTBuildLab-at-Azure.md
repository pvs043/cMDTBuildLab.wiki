Start Windows PowerShell ISE with administrative rights. Change directory to cMDTBuildLab\Azure
 
1. Run script:
``` powershell
  Set-PSRepository -Name PSGallery -InstallationPolicy Trusted
  Install-Module AzureRM
  Login-AzureRmAccount
  New-AzureRmResourceGroup -Name MDTBuildLab -Location "North Europe"
  New-AzureRmResourceGroupDeployment -ResourceGroupName MDTBuildLab -TemplateFile azuredeploy.json
```
