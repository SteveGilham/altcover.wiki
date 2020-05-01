# CSApi.IPrepareParameters interface

This type defines the Prepare (instrumentation) behaviour. The properties map on to the command line arguments for `altcover`

```csharp
public interface IPrepareParameters
```

## Members

| name | description |
| --- | --- |
| [AssemblyExcludeFilter](CSApi.IPrepareParameters/AssemblyExcludeFilter-apidoc) { get; } | Assembly names to exclude from instrumentation (linked to instrumented assemblies) |
| [AssemblyFilter](CSApi.IPrepareParameters/AssemblyFilter-apidoc) { get; } | Assembly names to exclude from instrumentation (linked by instrumented assemblies) |
| [AttributeFilter](CSApi.IPrepareParameters/AttributeFilter-apidoc) { get; } | Attribute names to exclude from instrumentation |
| [BranchCover](CSApi.IPrepareParameters/BranchCover-apidoc) { get; } | Indicate whether to omit ine coverage. Implies, and is compatible with, the -ReportFormat "opencover" option. Incompatible with `-LineCover`. |
| [CallContext](CSApi.IPrepareParameters/CallContext-apidoc) { get; } | Tracking either times of visits in ticks or designated method calls leading to the visits. |
| [CommandLine](CSApi.IPrepareParameters/CommandLine-apidoc) { get; } | Command and arguments for a launched process |
| [Defer](CSApi.IPrepareParameters/Defer-apidoc) { get; } | Indicate whether to defer writing runner-mode coverage data until process exit. |
| [Dependencies](CSApi.IPrepareParameters/Dependencies-apidoc) { get; } | Assembly paths to resolve missing references. |
| [ExposeReturnCode](CSApi.IPrepareParameters/ExposeReturnCode-apidoc) { get; } | Gets whether to report any non-zero return code from a launched process. |
| [FileFilter](CSApi.IPrepareParameters/FileFilter-apidoc) { get; } | Source file names to exclude from instrumentation |
| [InPlace](CSApi.IPrepareParameters/InPlace-apidoc) { get; } | Indicate whether to instrument the inputDirectory, rather than the outputDirectory (e.g. for `dotnet test`) |
| [InputDirectories](CSApi.IPrepareParameters/InputDirectories-apidoc) { get; } | Folder or folders containing assemblies to instrument (default: current directory) |
| [Keys](CSApi.IPrepareParameters/Keys-apidoc) { get; } | Strong name key or keys that were used to sign the inputs |
| [LineCover](CSApi.IPrepareParameters/LineCover-apidoc) { get; } | Indicate whether to omit branch coverage. Implies, and is compatible with, the -ReportFormat "opencover" option. Incompatible with `-BranchCover`. |
| [LocalSource](CSApi.IPrepareParameters/LocalSource-apidoc) { get; } | Indicate whether to exclude for instrumentation code for which the source file is not present. |
| [MethodFilter](CSApi.IPrepareParameters/MethodFilter-apidoc) { get; } | Method names to exclude from instrumentation |
| [MethodPoint](CSApi.IPrepareParameters/MethodPoint-apidoc) { get; } | Indicate whether to record only whether a method has been visited or not. Overrides the `LineCover` and `BranchCover` options. |
| [OutputDirectories](CSApi.IPrepareParameters/OutputDirectories-apidoc) { get; } | Folder or folders to receive the instrumented assemblies and their companions (default: sub-folder `__Instrumented` of the current directory; or `__Saved` if `-Inplace` is set). |
| [PathFilter](CSApi.IPrepareParameters/PathFilter-apidoc) { get; } | Source file paths to exclude from instrumentation |
| [ReportFormat](CSApi.IPrepareParameters/ReportFormat-apidoc) { get; } | Generate the report in the specified format (NCover or the default OpenCover) |
| [Save](CSApi.IPrepareParameters/Save-apidoc) { get; } | Indicate whether to write raw coverage data to file for later processing |
| [ShowGenerated](CSApi.IPrepareParameters/ShowGenerated-apidoc) { get; } | Indicate whether to mark generated code with a visit count of -2 (Automatic) for the Visualizer if unvisited |
| [ShowStatic](CSApi.IPrepareParameters/ShowStatic-apidoc) { get; } | Indicate whether to instrument and show code that is by default skipped as trivial. |
| [SingleVisit](CSApi.IPrepareParameters/SingleVisit-apidoc) { get; } | Indicate whether to record only the first hit at any location. Incompatible with `-CallContext`. |
| [SourceLink](CSApi.IPrepareParameters/SourceLink-apidoc) { get; } | Indicate whether to display sourcelink URLs rather than file paths if present. |
| [StrongNameKey](CSApi.IPrepareParameters/StrongNameKey-apidoc) { get; } | The default strong naming key to apply to instrumented assemblies |
| [SymbolDirectories](CSApi.IPrepareParameters/SymbolDirectories-apidoc) { get; } | Additional folder or folders to search for matching symbols for the assemblies in the input directory |
| [TypeFilter](CSApi.IPrepareParameters/TypeFilter-apidoc) { get; } | Type names to exclude from instrumentation |
| [VisibleBranches](CSApi.IPrepareParameters/VisibleBranches-apidoc) { get; } | Indicate whether to hide complex internal IL branching implementation details in switch/match constructs, and just show what the source level logic implies. |
| [XmlReport](CSApi.IPrepareParameters/XmlReport-apidoc) { get; } | The output report template file (default: coverage.xml in the current directory) |
| [ZipFile](CSApi.IPrepareParameters/ZipFile-apidoc) { get; } | Indicate whether to emit the XML report inside a zip archive. |
| [ToParameters](CSApi.IPrepareParameters/ToParameters-apidoc)() | Returns the F#-defined equivalent type |
| [Validate](CSApi.IPrepareParameters/Validate-apidoc)() | Check whether the parameters are sensible |
| [WhatIf](CSApi.IPrepareParameters/WhatIf-apidoc)() | Performs validation (implies `Validate`) suitable for a PowerShell `-WhatIf` query; the return type has form |

## See Also

* class [CSApi](CSApi-apidoc)
* namespace [AltCover](../AltCover.CSApi-apidoc)

<!-- DO NOT EDIT: generated by xmldocmd for AltCover.CSApi.dll -->
