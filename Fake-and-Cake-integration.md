# F# Fake and Cake integration v7.x

APIs for use with build scripting tools are provided in the `AltCover.Cake.dll` and `AltCover.Fake.dll` assemblies, which are present in the `AltCover.Api` nuget package

* [Fake integration](#fake-integration)
* [Cake integration](#cake-integration)

# Fake integration 
Found in `AltCover.Fake.dll`  
Detailed API documentation is [presented here](AltCover.Fake/Fake-apidoc).

### Example
Driving `dotnet test` in a Fake script
```
open AltCover
...
  let ForceTrue = DotNet.CLIOptions.Force true  
  let p2 = { Primitive.PrepareOptions.Create() with CallContext = [| "[Fact]"; "0" |]
                                                    AssemblyFilter = [| "xunit" |] }
  let pp2 = FSApi.PrepareOptions.Primitive p2
  let c2 = Primitive.CollectOptions.Create()
  let cc2 = FSApi.CollectOptions.Primitive c2

  let setBaseOptions (o : DotNet.Options) =
    { o with WorkingDirectory = Path.getFullName "./_DotnetTest"
             Verbosity = Some DotNet.Verbosity.Minimal }

  DotNet.test
    (fun to' ->
    { to'.WithCommon(setBaseOptions).WithAltCoverOptions pp2 cc2 ForceTrue })
    "dotnettest.fsproj"
```

# Cake integration 

Found in `AltCover.Cake.dll`  
Detailed API documentation is [presented here](AltCover.Cake/AltCover.Cake-apidoc).