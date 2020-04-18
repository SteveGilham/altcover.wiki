# F# Fake and Cake integration v7.x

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
In `AltCover.Cake.dll`
```
    public static class AltCover.Cake.Api
    {
        [CakeMethodAlias]
        public static int Prepare(this ICakeContext context, IPrepareArgs p, ILogArgs l = null)
        [CakeMethodAlias]
        public static int Collect(this ICakeContext context, ICollectArgs c, ILogArgs l = null)
        [CakeMethodAlias]
        public static string ImportModule(this ICakeContext context)
        [CakeMethodAlias]
        public static string Version(this ICakeContext context)
    }
```
which wraps the core API; if no logging support is supplied, then Cake logging at an appropriate severity is used.
```
    public class AltCover.Cake.AltCoverSettings
    {
        public PrepareArgs PreparationPhase { get; set; }
        public CollectArgs CollectionPhase { get; set; }
        public ICLIArg Force { get; set; }
        // Apply these settings in a pipeline
        public Func<ProcessArgumentBuilder, ProcessArgumentBuilder> Customize() 
        public Func<ProcessArgumentBuilder, ProcessArgumentBuilder> Concatenate(Func<ProcessArgumentBuilder,        ProcessArgumentBuilder> customIn)
    }
```
combines the arguments into one object, and
```
    [CakeAliasCategory("DotNetCore")]
    public static class AltCover.Cake.DotNet
    {
        [CakeMethodAlias]
        [CakeAliasCategory("Test")]
        public static void DotNetCoreTest(
                    this ICakeContext context,
                    FilePath project,
                    DotNetCoreTestSettings settings,
                    AltCoverSettings altcover)
   }
```
hooks into the Cake wrapper for `dotnet test` and injects the AltCover command line arguments as specified.  Equivalent to
```
            settings.ArgumentCustomization = altcover.Concatenate(settings.ArgumentCustomization);
            context.DotNetCoreTest(project.FullPath, settings);
```