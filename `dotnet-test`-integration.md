Available from release 3.0.488, this parallels the facility in [coverlet](https://github.com/tonerdo/coverlet); it is equivalent to doing `AltCover --inplace --save` in the project output directory before the tests are run, then `AltCover Runner --collect` after, then deleting the instrumented files and moving the saved originals back in place.

_Note: With `AltCover`, there is no requirement that the assembly from which coverage is gathered be distinct from the assembly that contains the tests._  Use `/p:AltCoverAssemblyExcludeFilter` if you want to exclude the unit tests from coverage.

## To Use this option
Install into your test project 
```
dotnet add package AltCover
```
(or `package altcover.api` from release 4.0.600 or `package altcover.dotnet` from release 3.5.550) and switch on to run
```
dotnet test /p:AltCover=true
```

In the default operation it will produce OpenCover format output in a file `coverage.xml` (or in the case of multiple target frameworks, and from release 4.0.600, files of the form `coverage.$(TargetFramework).xml` for each such target) in your project directory.
And if you want more control over what happens to the files, then is is still possible to use `AltCover` in its original, explicit, mode -- just don't use the `/p:AltCover=true` switch.

## Other parameters

* `/p:AltCoverXmlReport=`"path to the xml report"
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
* `/p:AltCoverIpmo=true` to emit the `Import-Module` command needed to register the `pwsh` support
* `/p:AltCoverGetVersion=true` to emit the current AltCover version
* `/p:AltCoverForce=true` to force delete any left-over `__Saved` folders from previous runs (new at v 5.0; see [Issue #46](https://github.com/SteveGilham/altcover/issues/46))
* `/p:AltCoverFailFast=true` to skip coverage collection if the unit tests fail (new at v 5.1)

**Note**: As MSBuild informational output is suppressed by default with `dotnet test`, and log verbosity has no fine-grained control, the `-v m` (`--verbosity minimal`) option is needed to show the progress and summary information for the instrumentation and collection process if this is desired.

**Note**: In the case of multiple target frameworks the framework identifier will be inserted ahead of the extension (if any) of the file name given in `/p:AltCoverXmlReport` just as for the default `coverage.xml` name.

## Example
```
dotnet test /p:AltCover=true /p:AltCoverXmlreport=".\altcover.xml" /p:AltCoverAssemblyFilter=NUnit
```
Chooses a different report name, and excludes the `NUnit3.TestAdapter` assembly that comes with its pdb files, and gets instrumented by default.
