Up to the point of commit [c9f1e9d](https://github.com/SteveGilham/altcover/commit/c9f1e9d163674c12667fa3c429d612454a0f3b03) (so all releases up to and including 2.0.300) trying to `dotnet run altcover.core.fsproj` for platform values other than `AnyCPU` would fail to build, because a compilation constant was missing.

That accomplished, if the environment variable `Platform` is set to `x86`, the default 64-bit `dotnet` will happily perform the build and generate an assembly with architecture property of x86; but it will not execute them, producing a `BadImageFormatException` when it tries.

# I want to inject an x86 architecture recorder assembly into my x86 architecture system

## The x86 SDK is available

If the x86 SDK is installed, then simply explicitly use that version
```
C:\Program Files (x86)\dotnet\dotnet.EXE run --project <path to>/altcover.core.fsproj --configuration Release -- ...
```

## I only have the x86 runtime available

This is the case on AppVeyor VS2017 build images -- by default they have the x64 SDK installed, but only the x86 runtime, not the SDK.  

In this case, the environment variable `Platform` is set to `x86`, then an instrumentation step can be done by building the x86 architecture altcover with the 64-bit SDK, then running it under the 32-bit version
```
C:\Program Files\dotnet\dotnet.EXE  build altcover.core.fsproj --configuration Release
C:\Program Files (x86)\dotnet\dotnet.EXE <path to installed package>\tools\netcoreapp2.0\AltCover\_Binaries/AltCover/Release+x86/netcoreapp2.0/AltCover.dll -x "..." -o "..." -i "..."
```
and this will inject a matching x86 architecture recorder assembly into the target.  So assuming what downstream test you have works under `C:\Program Files (x86)\dotnet\dotnet.EXE`, you should be good.

# I want to inject an AnyCPU architecture recorder assembly into my system

Build the AnyCPU altcover through the solution
```
C:\Program Files\dotnet\dotnet.EXE  build <path to installed package>\tools\netcoreapp2.0/altcover.dotnet.sln --configuration Release
```
and then invoke the generated assembly directly e.g.
```
C:\Program Files (x86)\dotnet\dotnet.EXE <path to installed package>\tools\netcoreapp2.0\_Binaries/AltCover/Release+AnyCPU/netcoreapp2.0/AltCover.dll -x "..." -o "..." -i "..."
```

# Other problems you may encounter if you don't have the x86 SDK

These are cross-bitness issues intrinsic to the `dotnet` toolset. 

* `C:\Program Files (x86)\dotnet\dotnet.EXE test --no-build` doesn't work, because there's only the runtime, not the SDK.
* `C:\Program Files\dotnet\dotnet.EXE test --no-build` on an x86 target, with the NUnit adapter, at least, finds no unit tests.