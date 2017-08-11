1. Prepare your DEV environment:
``` powershell
  Set-PSRepository -Name PSGallery -InstallationPolicy Trusted
  Install-Module AzureRM
```
2. Create Resource Group for deployment:
``` powershell
  Login-AzureRmAccount
  New-AzureRmResourceGroup -Name cMDTBuildLab -Location "North Europe"
```
3. Install template from azuredeploy.json:<br>
  (cd to cMDTBuildLab\Azure)
``` powershell
  New-AzureRmResourceGroupDeployment -ResourceGroupName cMDTBuildLab -TemplateFile azuredeploy.json
```
