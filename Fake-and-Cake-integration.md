# F# Fake and Cake integration v7.x

APIs for use with build scripting tools are provided in the `AltCover.Fake.dll` and `AltCover.Fake.dll` assemblies, which are present in the `AltCover.Api` nuget package

* [Fake integration ](#fake-integration)
* [Cake integration ](#cake-integration)

# Fake integration 
In `AltCover.Fake.dll`

## `module AltCover.Fake.Trace`
* `static member Create() : FSApi.Logging`
Returns an instance of the core API Logging type that hooks into the `Fake.Core.Trace` facilities

## `type AltCover.Fake.Implementation`

```
[<NoComparison>]
type Implementation =
  | DotNetCore
  | Framework
```
to indicate which command-line executable from the current NuGet package to return

## `type AltCover.Fake.Api`

* `static member Collect : args:FSApi.CollectParams * ?log:FSApi.Logging -> int`
* `static member ImportModule : unit -> string`
* `static member Prepare : args:FSApi.PrepareParams * ?log:FSApi.Logging -> int`
* `static member Version : unit -> string`
* `static member ToolPath : Implementation -> string`

wraps the core API functions.  If the optional logging argument is not given, then `AltCover.Fake.Trace.Default` is assumed.
The `int` results are 0 for success and otherwise for failure (this would be the return code of the operation if run as a command-line function); and string return is the location of the indicated command-line executable from the current NuGet package

## `type Fake.DotNet.DotNet.TestOptions` Extension method (in module `AltCover.Fake.DotNet`)

* `member self.WithAltCoverParameters (prepare:PrepareParameters) (collect:CollectParameters) : Fake.DotNet.DotNet.TestOptions`
Adds the result of `AltCover.DotNet.ToTestArguments` to the `CustomParams` member of the `Common` member
* `member self.WithAltCoverImportModule () : Fake.DotNet.DotNet.TestOptions`
Adds "/p:AltCoverImportModule=true"  to the `CustomParams` member of the `Common` member
* `member self.WithAltCoverGetVersion () : Fake.DotNet.DotNet.TestOptions`
Adds "/p:AltCoverGetVersion=true"  to the `CustomParams` member of the `Common` member

### Example
```
open AltCover
...
  let ForceTrue = DotNet.CLIArgs.Force true  
  let p2 = { Primitive.PrepareParameters.Create() with CallContext = [| "[Fact]"; "0" |]
                                                       AssemblyFilter = [| "xunit" |] }
  let pp2 = FSApi.PrepareParameters.Primitive p2
  let c2 = Primitive.CollectParameters.Create()
  let cc2 = FSApi.CollectParameters.Primitive c2

  let setBaseOptions (o : DotNet.Options) =
    { o with WorkingDirectory = Path.getFullName "./_DotnetTest"
             Verbosity = Some DotNet.Verbosity.Minimal }

  DotNet.test
    (fun to' ->
    { to'.WithCommon(setBaseOptions).WithAltCoverParameters pp2 cc2 ForceTrue })
    "dotnettest.fsproj"
```

# Cake integration 

Found in `AltCover.Cake.dll`
Detailed API documentation is [presented here](AltCover.Cake/AltCover.Cake-apidoc).