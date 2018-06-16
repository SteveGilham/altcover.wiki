Use `Import-Module` either by specific path, or add the appropriate directory to your `PSModulePath` and do a simple `ipmo`

## Windows Powershell (5.x, powershell.exe)
```
Import-Module path/to/packges/altcover/<version>/tools/net45/AltCover.PowerShell.dll
```
## PowerShell Core (6.x, pwsh/pwsh.exe)
```
Import-Module path/to/altcover/<version>/tools/netcoreapp2.0/AltCover.PowerShell.dll
```
e.g.
```
Import-Module  $env:USERPROFILE/.nuget/packages/altcover/<version>/tools/netcoreapp2.0/AltCover.PowerShell.dll
```
or `$env:HOME` for non-Windows platforms.

## Cmdlets
###    Invoke-AltCover
```
NAME
    Invoke-AltCover

SYNTAX
    Invoke-AltCover [-Runner] -RecorderDirectory <string> [-WorkingDirectory <string>] [-Executable <string>]
    [-LcovReport <string>] [-Threshold <string>] [-Cobertura <string>] [-OutputFile <string>] [-CommandLine
    <string[]>]  [<CommonParameters>]

    Invoke-AltCover [-CommandLine <string[]>] [-InputDirectory <string>] [-OutputDirectory <string>] [-SymbolDirectory
    <string[]>] [-Dependency <string[]>‡] [-Key <string[]>†] [-StrongNameKey <string>†] [-XmlReport <string>] [-FileFilter <string[]>]
    [-AssemblyFilter <string[]>] [-AssemblyExcludeFilter <string[]>] [-TypeFilter <string[]>] [-MethodFilter
    <string[]>] [-AttributeFilter <string[]>] [-CallContext <string[]>] [-OpenCover] [-InPlace] [-Save]
    [<CommonParameters>]


ALIASES
    None


REMARKS
    None
```

† = Mono/.net Framework build only
‡ = .net core builds only  

The arguments parallel the command-line executable; the main difference is that `-Runner` is a switch parameter that selects the runner-mode parameter set if present.

The "working directory" used where mentioned in the parameter descriptions is the current set location in PowerShell, **_not_** the underlying current directory.

###    ConvertTo-Cobertura
```
NAME
    ConvertTo-Cobertura

SYNTAX
    ConvertTo-Cobertura [-XmlDocument] <xml> [[-OutputFile] <string>]  [<CommonParameters>]

    ConvertTo-Cobertura [-InputFile] <string> [[-OutputFile] <string>]  [<CommonParameters>]


ALIASES
    None


REMARKS
    None
```
Takes either OpenCover or classic NCover format input as an `XmlDocument` (type `[xml]` in PowerShell terms), as an argument or from the object pipeline.
Writes the Cobertura report to the object pipeline as an `XDocument`, and optionally to a file
###    ConvertTo-Lcov
```
NAME
    ConvertTo-Lcov

SYNTAX
    ConvertTo-Lcov [-XmlDocument] <xml> [-OutputFile] <string>  [<CommonParameters>]

    ConvertTo-Lcov [-InputFile] <string> [-OutputFile] <string>  [<CommonParameters>]


ALIASES
    None


REMARKS
    None
```
Takes either OpenCover or classic NCover format input as an `XmlDocument` (type `[xml]` in PowerShell terms), as an argument or from the object pipeline.
Writes the Lcov report to a file
###    ConvertTo-NCover
```
NAME
    ConvertTo-NCover

SYNTAX
    ConvertTo-NCover [-XmlDocument] <IXPathNavigable> [-OutputFile] <string>  [<CommonParameters>]

    ConvertTo-NCover [-InputFile] <string> [-OutputFile] <string>  [<CommonParameters>]


ALIASES
    None


REMARKS
    None
```
Takes OpenCover format input either as an `XmlDocument` (type `[xml]` in PowerShell terms) from the object pipeline or from a file.
Writes the classic NCover format report to the pipeline as an `[xml]`, and, optionally, to a file.
###    ConvertFrom-NCover
```
NAME
    ConvertFrom-NCover

SYNTAX
    ConvertFrom-NCover [-XmlDocument] <IXPathNavigable> [-Assembly] <string[]> [[-OutputFile] <string>]
    [<CommonParameters>]

    ConvertFrom-NCover [-InputFile] <string> [-Assembly] <string[]> [[-OutputFile] <string>]  [<CommonParameters>]


ALIASES
    None


REMARKS
    None
```
Takes classic NCover format input either as an `XmlDocument` (type `[xml]` in PowerShell terms) from the object pipeline or from a file.
Writes the OpenCover format report to the pipeline as an `[xml]`, and, optionally, to a file.  The report will contain data for the assemblies listed as the `-Assembly` argument and that are in the NCover input.
###    ConvertTo-BarChart
```
NAME
    ConvertTo-BarChart

SYNTAX
    ConvertTo-BarChart [-XmlDocument] <IXPathNavigable> [[-OutputFile] <string>]  [<CommonParameters>]

    ConvertTo-BarChart [-InputFile] <string> [[-OutputFile] <string>]  [<CommonParameters>]


ALIASES
    None


REMARKS
    None
```
Generates an HTML report, based on the old NCover 1.5.8 XSLT, for both NCover and OpenCover coverage format data.  The input is as a file name or an `[xml]` from the pipeline, the output is to the pipeline as an `[xml]`, and, optionally, to a file. 
###    ConvertTo-XDocument
```
NAME
    ConvertTo-XDocument

SYNTAX
    ConvertTo-XDocument [-XmlDocument] <xml>  [<CommonParameters>]


ALIASES
    None


REMARKS
    None
```
Takes an `[xml]` in and puts an `XDocument` to the object pipeline
###    ConvertTo-XmlDocument
```
NAME
    ConvertTo-XmlDocument

SYNTAX
    ConvertTo-XmlDocument [-XDocument] <XDocument>  [<CommonParameters>]


ALIASES
    None


REMARKS
    None
```
Takes an `XDocument` in and puts an `[xml]` to the object pipeline