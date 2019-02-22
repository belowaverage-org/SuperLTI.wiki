**1. SuperLTI.exe is launched and elevates the process to run as administrator.**

**2. SuperLTI.exe looks for a SuperLTI.zip file in the current [working directory](https://en.wikipedia.org/wiki/Working_directory).**

**3. SuperLTI.exe creates a folder located at C:\SuperLTI**

**4. SuperLTI.exe Copies the SuperLTI.zip file from the current working directory to C:\SuperLTI**

**5. SuperLTI.exe extracts the ZIP file to C:\SuperLTI\***

**6. SuperLTI.exe captures the current [Execution Policy](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-6).**

**7. SuperLTI.exe sets the execution policy to bypass mode.**

**8. SuperLTI.exe runs the SuperLTI.ps1 file located at C:\SuperLTI\SuperLTI.ps1**

**9. SuperLTI.exe sets the execution policy back to what it originally was.**

**10. SuperLTI.exe deletes the C:\SuperLTI directory.**