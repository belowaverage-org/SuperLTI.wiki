**1. SuperLTI.exe is launched and elevates the process to run as administrator.**

**2. SuperLTI.exe looks for a SuperLTI.zip file in the current [working directory](https://en.wikipedia.org/wiki/Working_directory).**

**3. SuperLTI.exe extracts the ZIP file to C:\SuperLTI\***

**4. SuperLTI.exe captures the current [Execution Policy](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-6).**

**5. SuperLTI.exe sets the execution policy to bypass mode.**

**6. SuperLTI.exe runs the SuperLTI.ps1 file located at C:\SuperLTI\SuperLTI.ps1**

**7. SuperLTI.exe sets the execution policy back to what it originally was.**

**8. SuperLTI.exe deletes the C:\SuperLTI directory.**