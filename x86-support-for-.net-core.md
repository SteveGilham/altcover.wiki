**Work In Progress. Watch this space.**

Up to the point of commit c9f1e9d163674c12667fa3c429d612454a0f3b03 (so all releases up to and including 2.0.300) trying to `dotnet run altcover.core.fsproj` for platform values other than `AnyCPU` would fail to build, because a compilation constant was missing.

That accomplished, if the environment variable `Platform` is set to `x86`, the default 64-bit `dotnet` will happily perform the build and generate an assembly with architecture property of x86; but it will not execute them, producing a `BadImageFormatException` when it tries.

## With the x86 SDK available

If the x86 SDK is installed, then simply explicitly using that version to do the `dotnet run` and `dotnet test` operations -- `C:\Program Files (x86)\dotnet\dotnet.EXE run` and `C:\Program Files (x86)\dotnet\dotnet.EXE test` will work.  

## With only the x86 runtime available

This is the case on AppVeyor VS2017 build images -- by default they have the x64 SDK installed, but only the x86 runtime, not the SDK.  

In this case, if your target assembly is built to x86 architecture, then an instrumentation step can be done by
```
C:\Program Files\dotnet\dotnet.EXE  build altcover.core.fsproj --configuration Release
C:\Program Files (x86)\dotnet\dotnet.EXE <path to installed package>\tools\netcoreapp2.0\AltCover\_Binaries/AltCover/Release+x86/netcoreapp2.0/AltCover.dll -x "..." -o "..." -i "..."
```
and this will inject a matching x86 architecture recorder assembly into the target.  So assuming what downstream test you have works under `C:\Program Files (x86)\dotnet\dotnet.EXE`, you should be good.

However, the likely next problem encountered is that `C:\Program Files (x86)\dotnet\dotnet.EXE test --no-build` doesn't work (because there's only the runtime, not the SDK).  And if the target assembly is built to x86 architecture, `C:\Program Files\dotnet\dotnet.EXE test --no-build` with the NUnit adapter, at least, finds no unit tests.

To generate AnyCPU architecture for altcover, then
```
C:\Program Files\dotnet\dotnet.EXE  build <path to installed package>\tools\netcoreapp2.0/altcover.dotnet.sln --configuration Release
```
and then invoke the generated assembly directly e.g.
```
C:\Program Files (x86)\dotnet\dotnet.EXE <path to installed package>\tools\netcoreapp2.0\AltCover\../_Binaries/AltCover/Release+AnyCPU/netcoreapp2.0/AltCover.dll -x "..." -o "..." -i "..."
C:\Program Files (x86)\dotnet\dotnet.EXE <path to installed package>\tools\netcoreapp2.0\AltCover\../_Binaries/AltCover/Release+AnyCPU/netcoreapp2.0/AltCover.dll Runner -x "C:\Program Files\dotnet\dotnet.EXE" -r "..." -- test --no-build --configuration Debug <project>
