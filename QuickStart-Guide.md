# I really want coverage for my .net core unit test project right now

Install into your test project 
```
dotnet add package AltCover
```
and run
```
dotnet test /p:AltCover=true
```
The OpenCover format output will be in file `coverage.xml` in the project directory

# I need a different output format

Choose one or both of LCov or Cobertura like this
```
dotnet test /p:AltCover=true /p:Cobertura=<path to file> /p:LcovReport=<path to file>
```
or
```
dotnet test /p:AltCover=true /p:OpenCover=false
```
for NCover format

# I'm still using the full Framework on Windows or Mono on *nix
```
MSBuild MySolution.sln
cd <Unit Test project $(OutputDir)>
<path to>/AltCover.exe
cd ./__Instrumented
```
and run unit tests against the files there

# But what about ... ?

You probably need to read [the full usage guide](https://github.com/SteveGilham/altcover/wiki/Usage).


