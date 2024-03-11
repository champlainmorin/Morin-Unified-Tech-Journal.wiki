# Commands Used (Bolded Indicates PS Command)
* `sudo apt install './code...'` to install VSCode from a the .deb file downloaded from Microsoft.
* **`New-ModuleManifest -path .\480-utils.psd1 -Author 'Morin' -CompanyName 'Morin' -RootModule '480-utils.psm1' -Description 'vSphere automation module'`** for creating a new module manifest for our new PowerShell module.
* `touch 480-utils.psm1` in order to create the PowerShell module file.
* **`Import-Module '480-utils' -Force`** forcibly reloading the module.

# Begin
In order to begin, simply create a new directory structure anywhere, called `./modules/480-utils/` and `cd` into `480-utils`. Then run the above command starting with `New-ModuleManifest` in PS, and also the `touch 480-utils.psm1` command. After that is done, then open the $profile variable by running `code $profile` in PowerShell and adding the path to the first folder in this new directory structure to PowerShell's module directory list, like so:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/ae3cf743-4dd5-46b3-b27a-0d847195a203)

Don't forget to save the file.

Then restart VSCode, and run the `Import-Module` command as seen above in VSCode. Don't forget to install PowerShell's extension in VSCode either. 