Available from release 3.0.488, this parallels the facility in [coverlet](https://github.com/tonerdo/coverlet); it is equivalent to doing `AltCover --inplace --save` in the project output directory before the tests are run, then `AltCover Runner --collect` after, then deleting the instrumented files and moving the saved originals back in place.

_Note: With `AltCover`, there is no requirement that the assembly from which coverage is gathered be distinct from the assembly that contains the tests._  Use `/p:AssemblyExcludeFilter` if you want to exclude the unit tests from coverage.

## To Use this option
Install into your test project 
```
dotnet add package AltCover
```
and switch on to run
```
dotnet test /p:AltCover=true
```

In the default operation it will produce OpenCover format output in a file `coverage.xml` in your project directory.
And if you want more control over what happens to the files, then is is still possible to use `AltCover` in its original, explicit, mode -- just don't use the `/p:AltCover=true` switch.

## Other parameters

* `/p:XmlReport=`"path to the xml report"
* `/p:OpenCover="true|false"` - set "false" for NCover output
* `/p:FileFilter=`"semi-colon separated list of names"
* `/p:AssemblyFilter=`"semi-colon separated list of names"
* `/p:AssemblyExcludeFilter=`"semi-colon separated list of names"
* `/p:TypeFilter=`"semi-colon separated list of names"
* `/p:MethodFilter=`"semi-colon separated list of names"
* `/p:AttributeFilter=`"semi-colon separated list of names"
* `/p:CallContext=`"semi-colon separated list of names or numbers"
* `/p:LcovReport=`"path to lcov format result"
* `/p:Cobertura=`"path to cobertura format result"
* `/p:Threshold=`"percentage statement coverage required"

## Example
```
dotnet test /p:AltCover=true /p:Xmlreport=".\altcover.xml" /p:AssemblyFilter=NUnit
```
Chooses a different report name, and excludes the `NUnit3.TestAdapter` assembly that comes with its pdb files, and gets instrumented by default.
