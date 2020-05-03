# The AltCover.Fake package

This provides helpers to drive command-line AltCover (or `dotnet test` with AltCover) from any of the other packages.  In these scenarios, AltCover operates outside the Fake build process.
The slightly awkward `AltCoverFake` namespace was chosen to allow co-existence with the previous in-process API's `AltCover.Fake` names.

Requires Fake 5.18 or later

## `module AltCover_Fake.DotNet.Testing.Primitive`
This module is declared `[<RequireQualifiedAccess>]`

Included data types `CollectOptions` and `PrepareOptions` are otherwise identical to `module AltCover.Primitive` of the in-process API.

Detailed API documentation is [presented here](AltCover.Fake.DotNet.Testing.AltCover/Primitive-apidoc)

## `module AltCover_Fake.DotNet.Testing.TypeSafe`
This module is declared `[<RequireQualifiedAccess>]`

Included data types `CollectOptions` and `PrepareOptions` are otherwise identical to `module AltCover.TypeSafe` of the in-process API.

Detailed API documentation is [presented here](AltCover.Fake.DotNet.Testing.AltCover/TypeSafe-apidoc)


## `module AltCover_Fake.DotNet.Testing.AltCover`
This module is declared `[<RequireQualifiedAccess>]`
Included data types are a subset of `module AltCover.FSApi` of the in-process API

Detailed API documentation is [presented here](AltCover.Fake.DotNet.Testing.AltCover/Api-apidoc) and [here](AltCover.Fake.DotNet.Testing.AltCover/ApiExtension-apidoc).

### Example
```
open AltCover_Fake.DotNet.Testing
...
    let prep =
      { AltCover.PrepareOptions.Create() with XmlReport = xaltReport
                                              OutputDirectory = "./__UnitTestWithAltCover"
                                              StrongNameKey = keyfile
                                              OpenCover = false
                                              InPlace = false
                                              Save = false }
      |> AltCoverCommand.Prepare
    { AltCoverCommand.Options.Create prep with ToolPath = altcover
                                               ToolType = AltCover.ToolType.Framework
                                               WorkingDirectory = xtestDirectory }
    |> AltCoverCommand.run
```

## module `AltCover_Fake.DotNet.Testing.DotNet`
This module is declared `[<RequireQualifiedAccess>]`
Contains type `CLIArgs` otherwise identical to the one in `module AltCover.DotNet`

## `type Fake.DotNet.DotNet.TestOptions` Extension methods (in module `AltCover_Fake.DotNet.DotNet`)
* `member self.WithParameters (prepare:AltCover.PrepareParams) (collect:AltCover.CollectParams) (force : AltCover_Fake.DotNet.Testing.DotNet.CLIArgs)  : Fake.DotNet.DotNet.TestOptions` (obsolete at v6.5)
* `member self.WithAltCoverParameters (prepare:AltCover.PrepareParams) (collect:AltCover.CollectParams) (force : AltCover_Fake.DotNet.Testing.DotNet.CLIArgs)  : Fake.DotNet.DotNet.TestOptions` (from v6.5)
Adds the specified set of arguments to the `CustomParams` member of the `Common` member
* `member self.WithImportModule () : Fake.DotNet.DotNet.TestOptions`
Adds "/p:AltCoverIpmo=true"  to the `CustomParams` member of the `Common` member
* `member self.WithGetVersion () : Fake.DotNet.DotNet.TestOptions`
Adds "/p:AltCoverGetVersion=true"  to the `CustomParams` member of the `Common` member

### Example
```
open AltCover_Fake.DotNet.DotNet
open AltCover_Fake.DotNet.Testing
open Fake.Core
open Fake.DotNet
...
  let ForceTrue = DotNet.CLIArgs.Force true
    let p0 = Primitive.PrepareParams.Create()
    let pp0 = AltCover.PrepareParams.Primitive p0
    let c0 = Primitive.CollectParams.Create()
    let p1 = { p0 with CallContext = [ "[Fact]"; "0" ]
                       AssemblyFilter = [| "xunit" |] }
    let pp1 = AltCover.PrepareParams.Primitive p1
    let cc0 = AltCover.CollectParams.Primitive c0
    DotNet.test
      (fun to' ->
      (to'.WithParameters pp1 cc0 ForceTrue |> withCLIArgs)
      "dotnettest.fsproj"


  let p2 = { AltCover.PrepareParams.Create () with CallContext = [| "[Fact]"; "0" |] }
  let c2 = AltCover.CollectParams.Create()

  let setBaseOptions (o:DotNet.Options) =
    { o with WorkingDirectory = Path.getFullName "./_DotnetTest"
             Verbosity = Some DotNet.Verbosity.Minimal }

  DotNet.test (fun to' -> to'.WithCommon(setBaseOptions).WithParameters p2 c2 ForceTrue) "dotnettest.fsproj"
```
