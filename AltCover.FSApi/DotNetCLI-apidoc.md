
# namespace `AltCover.FSApi`
```
namespace AltCover.FSApi
```
## module `DotNetCLI`
Composes the input options into a command line for `dotnet test`
```

  [<RequireQualifiedAccess>]
  module DotNetCLI = begin
    val ToTestArgumentList :
      prepare:AltCover.OptionApi.PrepareOptions ->
        collect:AltCover.OptionApi.CollectOptions -> options:DotNet.CLIOptions -> string list

    val ToTestArguments :
      prepare:AltCover.OptionApi.PrepareOptions ->
        collect:AltCover.OptionApi.CollectOptions -> options:DotNet.CLIOptions -> string
  end
```
The former creates the `/p:AltCoverXXX="yyy"` elements for a `dotnet test` invocation as a list of strings, the latter concatenates them, with space separators, into a single command line string.
