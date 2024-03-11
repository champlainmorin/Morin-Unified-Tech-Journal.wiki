# Commands Used (Bolded Indicates PS Command)
* `sudo apt install './code...'` to install VSCode from a the .deb file downloaded from Microsoft.
* **`New-ModuleManifest -path .\480-utils.psd1 -Author 'Morin' -CompanyName 'Morin' -RootModule '480-utils.psm1' -Description 'vSphere automation module'`** for creating a new module manifest for our new PowerShell module.
* `touch 480-utils.psm1` in order to create the PowerShell module file.
* **`Import-Module '480-utils' -Force`** forcibly reloading the module.