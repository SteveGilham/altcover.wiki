# I really want coverage for my .net core unit test project right now

Get [the latest release from NuGet](https://www.nuget.org/packages/AltCover) by your preferred mechanism (`NuGet`, `paket`, `dotnet add`, ...), and then...

Instead of `dotnet test` do (in the same directory)
```
dotnet build
dotnet <path to>/AltCover.dll -i=./bin/Debug/netcoreapp2.0 --inplace --save --opencover
dotnet test --no-build
dotnet <path to>/AltCover.dll runner --collect -r=./bin/Debug/netcoreapp2.0
```
where `./bin/Debug/netcoreapp2.0` is the path to your binaries relative to the project (so if you're targeting a something other than netcoreapp2.0, amend to taste)

The original binaries will be in `./__Saved` (the ones in `./bin/Debug/netcoreapp2.0` having bee), the OpenCover format output will be in `./coverage.xml`

# I need a different output format

Choose one or both of LCov or Cobertura like this
```
dotnet build
dotnet <path to>/AltCover.dll -i=./bin/Debug/netcoreapp2.0 --inplace --save --opencover
dotnet test --no-build
dotnet <path to>/AltCover.dll runner --collect -r=./bin/Debug/netcoreapp2.0 --cobertura=<path to file> --lcovReport=<path to file>
```
or
```
dotnet build
dotnet <path to>/AltCover.dll -i=./bin/Debug/netcoreapp2.0 --inplace --save
dotnet test --no-build
dotnet <path to>/AltCover.dll runner --collect -r=./bin/Debug/netcoreapp2.0
```
for NCover format

# I'm still using the full Framework on Windows or Mono on *nix

```
MSBuild MySolution.sln
<path to>/AltCover.exe -i=<Unit Test project $(OutputDir)> --inplace --save --opencover
<run unit tests>
<path to>/AltCover.exe runner --collect -r=<Unit Test project $(OutputDir)>
```

# But what about ... ?

You probably need to read [the full usage guide](https://github.com/SteveGilham/altcover/wiki/Usage).


