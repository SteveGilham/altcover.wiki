Both the .net framework/mono and .net core releases publish MSBuld tasks from the main assembly (AltCover.exe or AltCover.dll, respectively) that wrap the command-line functionality (as documented here under [Usage](https://github.com/SteveGilham/altcover/wiki/Usage)).  The MSBuild tasks are named `AltCover.Prepare` and `AltCover.Collect`; the former is the instrumentation mode with `--opencover --save --inplace` as default, the latter is `runner` mode with `--collect` as default.  The full parameter lists are
```
InputDirectory
OutputDirectory
SymbolDirectories†
Dependencies†*
Keys†⁋
StrongNameKey⁋
XmlReport
FileFilter†
AssemblyFilter†
AssemblyExcludeFilter†
TypeFilter†
MethodFilter†
AttributeFilter†
CallContext†
OpenCover‡
InPlace‡
Save‡
CommandLine
```
where these parameters are all optional strings (default empty) except as noted  
† = optional array of strings, default empty  
‡ = Boolean, default `true`  
⁋ = Mono/.net Framework build only  
* =  .net core builds only

and
```
RecorderDirectory⸸
WorkingDirectory
Executable
LcovReport
Threshold
Cobertura
OutputFile

CommandLine
```
with all these parameters being optional strings (default empty) except as noted  
⸸ denotes a `[Required]` parameter  

The task parameters match the command line arguments in name and function, except that `SymbolDirectories` is pluralised, and `CommandLine` is everything after a `--` as one single string.  If `AltCover.Collect`'s `Executable` parameter is set, that switches the virtual `--collect` flag off.
