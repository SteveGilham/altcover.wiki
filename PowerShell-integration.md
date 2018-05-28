Use `Import-Module` either by specific path, or add the appropriate directory to your `PSModulePath` and do a simple `ipmo`

## Windows Powershell (5.x, powershell.exe)
```
Import-Module path/to/tools/net45/AltCover.PowerShell.dll
```
## PowerShell Core (6.x, pwsh/pwsh.exe)
```
Import-Module path/to/tools/netcoreapp2.0/AltCover.PowerShell.dll
```
## Cmdlets

```
NAME
    Invoke-AltCover

SYNTAX
    Invoke-AltCover [-Runner] -RecorderDirectory <string> [-WorkingDirectory <string>] [-Executable <string>]
    [-LcovReport <string>] [-Threshold <string>] [-Cobertura <string>] [-OutputFile <string>] [-CommandLine
    <string[]>]  [<CommonParameters>]

    Invoke-AltCover [-CommandLine <string[]>] [-InputDirectory <string>] [-OutputDirectory <string>] [-SymbolDirectory
    <string[]>] [-Key <string[]>] [-StrongNameKey <string>] [-XmlReport <string>] [-FileFilter <string[]>]
    [-AssemblyFilter <string[]>] [-AssemblyExcludeFilter <string[]>] [-TypeFilter <string[]>] [-MethodFilter
    <string[]>] [-AttributeFilter <string[]>] [-CallContext <string[]>] [-OpenCover] [-InPlace] [-Save]
    [<CommonParameters>]
```

The arguments parallel the command-line executable; the main difference is that `-Runner` is a switch parameter that selects the runner-mode parameter set if present.

The "working directory" used where mentioned in the parameter descriptions is the current set location in PowerShell, **_not_** the underlying current directory.

```
NAME
    ConvertTo-Cobertura

SYNTAX
    ConvertTo-Cobertura [-XmlDocument] <xml> [[-OutputFile] <string>]  [<CommonParameters>]
```
Takes either OpenCover or classic NCover format input as an `XmlDocument` (type `[xml]` in PowerShell terms), as an argument or from the object pipeline.
Writes the Cobertura report to the object pipeline as an `XDocument`, and optionally to a file

```
NAME
    ConvertTo-Lcov

SYNTAX
    ConvertTo-Lcov [-XmlDocument] <xml> [-OutputFile] <string>  [<CommonParameters>]
```
Takes either OpenCover or classic NCover format input as an `XmlDocument` (type `[xml]` in PowerShell terms), as an argument or from the object pipeline.
Writes the Lcov report to a file


