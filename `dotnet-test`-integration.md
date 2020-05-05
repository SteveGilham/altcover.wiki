Available from release 3.0.488, this parallels the facility in [coverlet](https://github.com/tonerdo/coverlet); it is equivalent to doing `AltCover --inplace --save` in the project output directory before the tests are run, then `AltCover Runner --collect` after, then deleting the instrumented files and moving the saved originals back in place.

[There is an API available](AltCover.FSApi/DotNet-apidoc) for use with build scripting that composes the appropriate command line.

_Note: With `AltCover`, there is no requirement that the assembly from which coverage is gathered be distinct from the assembly that contains the tests._  Use `/p:AltCoverAssemblyExcludeFilter` if you want to exclude the unit tests from coverage.


## To Use this option
Install into your test project 
```
dotnet add package AltCover
```
(or `package altcover.api` from release 4.0.600 or `package altcover.dotnet` from release 3.5.550 to 6.8.761) and switch on to run
```
dotnet test /p:AltCover=true
```

In the default operation it will produce OpenCover format output in a file `coverage.xml` (or in the case of multiple target frameworks, and from release 4.0.600, files of the form `coverage.$(TargetFramework).xml` for each such target) in your project directory.
And if you want more control over what happens to the files, then is is still possible to use `AltCover` in its original, explicit, mode -- just don't use the `/p:AltCover=true` switch.

## Other parameters

* `/p:AltCoverXmlReport=`"path to the xml report" default: `coverage.xml` in the project directory)
* `/p:AltCoverOpenCover="true|false"` - set "false" for NCover output
* `/p:AltCoverFileFilter=`"pipe '|' separated list of file name regexes"
* `/p:AltCoverPathFilter=`"pipe '|' separated list of file path regexes"
* `/p:AltCoverAssemblyFilter=`"pipe '|' separated list of names"
* `/p:AltCoverAssemblyExcludeFilter=`"pipe '|' separated list of names"
* `/p:AltCoverTypeFilter=`"pipe '|' separated list of names"
* `/p:AltCoverMethodFilter=`"pipe '|' separated list of names"
* `/p:AltCoverAttributeFilter=`"pipe '|' separated list of names"
* `/p:AltCoverCallContext=`"pipe '|' separated list of names or numbers"
* `/p:AltCoverLcovReport=`"path to lcov format result"
* `/p:AltCoverCobertura=`"path to cobertura format result"
* `/p:AltCoverThreshold=`"percentage statement coverage required"
* `/p:AltCoverDependencyList=`"pipe '|' separated list of paths"
* `/p:AltCoverSingle="true|false"` - set "true" to record only the first visit to each point
* `/p:AltCoverLineCover="true|false"` - set "true" to record only line coverage in OpenCover format
* `/p:AltCoverBranchCover="true|false"` - set "true" to record only branch coverage in OpenCover format
* `/p:AltCoverImportModule=true` to emit the `Import-Module` command needed to register the `pwsh` support (was `/p:AltCoverIpmo=true` before v7.0)
* `/p:AltCoverGetVersion=true|false` to emit the current AltCover version
* `/p:AltCoverForce=true|false` to force delete any left-over `__Saved` folders from previous runs (new at v 5.0; see [Issue #46](https://github.com/SteveGilham/altcover/issues/46))
* `/p:AltCoverFailFast=true|false` to skip coverage collection if the unit tests fail (new at v 5.1)
* `/p:AltCoverSourceLink=true|false` to opt for SourceLink document URLs for tracked files (new at v 5.2)
* `/p:AltCoverShowSummary=true|[ConsoleColor]` to echo the coverage summary to stdout (in the colour of choice, modulo what else your build process might be doing) if the string is a valid ConsoleColor name) N.B. if this option is present, with any non-empty value then the summary will be echoed (new at v 5.2)
* `/p:AltCoverSummaryFormat=[+][B|R]` to opt for a TeamCity summary with either `B` or `R` for branch coverage accordingly, with the OpenCover format summary also present if `+` is given (new at v 5.2)
* `/p:AltCoverKeys=`"pipe '|' separated list of paths to strong-name keys for re-signing assemblies (new at v 6.0)"
* `/p:AltCoverStrongNameKey=`"path to default strong-name key for assemblies (new at v 6.0)"
* `/p:AltCoverLocalSource=true|false` to ignore assemblies with `.pdb`s that don't refer to local source (new at v 6.2)"
* `/p:AltCoverVisibleBranches=true|false` to ignore compiler generated internal `switch`/`match` branches (new at v 6.2)"
* `/p:AltCoverShowStatic=-|+|++` to mark simple code like auto-properties in the coverage file (new at v 6.6)"
* `/p:AltCoverShowGenerated=true|false` to mark generated code in the coverage file (new at v 6.6)"

**Note**: The pipe character `|` is used as a separator because the previous choice of `;` didn't play nice with MSBuild. In v6.0.700 or later, to introduce a `|` into a regex, escape it in by doubling (`||`); if a triplet `|||` or longer is present, doubling gets grouped from the left.  Sample use : `/p:AltCoverAssemblyExcludeFilter='^(?!(NameA||NameB)).*$'` to include only `NameA` or `NameB`.

**Note**: As MSBuild informational output is suppressed by default with `dotnet test`, and log verbosity has no fine-grained control, the `-v m` (`--verbosity minimal`) option is needed to show the progress and summary information for the instrumentation and collection process if this is desired.

**Note**: In the case of multiple target frameworks the framework identifier will be inserted ahead of the extension (if any) of the file name given in `/p:AltCoverXmlReport` just as for the default `coverage.xml` name.

## Example
```
dotnet test /p:AltCover=true /p:AltCoverXmlreport=".\altcover.xml" /p:AltCoverAssemblyFilter=NUnit
```
Chooses a different report name, and excludes the `NUnit3.TestAdapter` assembly that comes with its pdb files, and gets instrumented by default.
