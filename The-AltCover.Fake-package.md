# The AltCover.Fake package

This provides helpers to drive command-line AltCover (or `dotnet test` with AltCover) from any of the other packages.  In these scenarios, AltCover operates outside the Fake build process.
The slightly awkward `AltCover_Fake` namespace was chosen to allow co-existence with the previous in-process API's `AltCover.Fake` names.

## `module AltCover_Fake.DotNet.Testing.Primitive`
This module is declared `[<RequireQualifiedAccess>]`
Included data types `CollectParams` and `PrepareParams` are otherwise identical to `module AltCover.Primitive` of the in-process API.  There is no `Logging` type.

## `module AltCover_Fake.DotNet.Testing.AltCover`
This module is declared `[<RequireQualifiedAccess>]`
Included data types are otherwise identical to `module AltCover.Primitive` of the in-process API, with the following exceptions

* `CollectParams` has no `Validate : bool -> string array` method
* `PrepareParams` has no `Validate : unit -> string array` method
* There is no `Logging` type
* There are the following extra types
```
[<NoComparison>]
type AltCover.ArgType =
  | Collect of CollectParams
  | Prepare of PrepareParams
  | ImportModule
  | GetVersion
```
defining the AltCover operation wanted
```
[<NoComparison>]
type AltCover.ToolType =
  | DotNet of string option
  | Mono of string option
  | Global
  | Framework
```
defining the AltCover executable type to be used (`Framework` defaults to running under Mono except on Windows, `Mono` means use Mono regardless).  The `string option` values allow for overriding the default `dotnet` or `mono` executables respectively.
```
[<NoComparison>]
type Params =
  { /// Path to the Altcover executable.
    ToolPath : string
    /// Which version of the tool
    ToolType : ToolType
    /// Working directory for relative file paths.  Default is the current working directory
    WorkingDirectory : string
    /// Command arguments
    Args : ArgType }

  static member Create a : ArgType -> Params
```
where the `Create` member defaults to the `altcover` global tool, using the current working directory, to run the supplied arguments. 

and finally, module-level functions
```
AltCover.composeCommandLine parameters : Params -> Fake.Core.CreateProcess<unit>
```
which takes an `AltCover.Params` and synthesises the command to execute, from which the full command line can be read
and
```
AltCover.Run  parameters : Params -> unit
```
which actually does the work.

### Example
```
open AltCover_Fake.DotNet.Testing
...
    let prep =
      { AltCover.PrepareParams.Create() with XmlReport = xaltReport
                                             OutputDirectory = "./__UnitTestWithAltCover"
                                             StrongNameKey = keyfile
                                             OpenCover = false
                                             InPlace = false
                                             Save = false }
      |> AltCover.Prepare
    { AltCover.Params.Create prep with ToolPath = altcover
                                       ToolType = AltCover.ToolType.Framework
                                       WorkingDirectory = xtestDirectory }
    |> AltCover.run
```

## module `AltCover_Fake.DotNet.Testing.DotNet`
This module is declared `[<RequireQualifiedAccess>]`
Contains type `CLIArgs` otherwise identical to the one in `module AltCover.DotNet`

## `type Fake.DotNet.DotNet.TestOptions` Extension methods (in module `AltCover_Fake.DotNet.DotNet`)
* `member self.WithParameters (prepare:AltCover.PrepareParams) (collect:AltCover.CollectParams) (force : AltCover_Fake.DotNet.Testing.DotNet.CLIArgs)  : Fake.DotNet.DotNet.TestOptions`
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
