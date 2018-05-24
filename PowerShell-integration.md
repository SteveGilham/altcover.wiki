Use `Import-Module` either by specific path, or add the appropriate directory to your `PSModulePath` 

## Windows Powershell (5.x, powershell.exe)
```
Import-Module path/to/tools/net45/AltCover.PowerShell.dll
```
## PowerShell Core (6.x, pwsh/pwsh.exe)
```
Import-Module path/to/tools/netcoreapp2.0/AltCover.PowerShell.dll
```
## All versions

This adds an `Invoke-AltCover` cmdlet with arguments that parallel the command-line executable; the main difference is that `-Runner` is a switch parameter that selects the runner-mode parameter set if present.

The "working directory" used where mentioned in the parameter descriptions is the current set location in PowerShell, **_not_** the underlying current directory.

