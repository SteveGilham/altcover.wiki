# F# Utilities API v7.x

The API is extended in `AltCover.FSApi.dll`, which includes APIs used by the PowerShell cmdlets, plus support for `dotnet test` integration.  The C#-style API documentation is [here](AltCover.FSApi/AltCover.FSApi-apidoc).  This functionality is present in all NuGet packages except the `altcover.visualizer` global tool package.


### `module AltCover.DotNet` (Requires qualified access)

```
type CLIArgs =
  | Force of bool
  | FailFast of bool
  | ShowSummary of String
  | Many of CLIArgs seq
  member ForceDelete : unit -> bool
  member Fast : unit -> bool
  member Summary : unit -> String
```
controls whether a left-over `__Saved` directory from a previous run should be forcibly deleted (default `false`) -- see Issue #46

* `ToTestArgumentList : AltCover.FSApi.PrepareParams -> AltCover.FSApi.CollectParams -> AltCover.Dotnet.CLIArgs -> string list`
* `ToTestArguments : AltCover.FSApi.PrepareParams -> AltCover.FSApi.CollectParams -> AltCover.Dotnet.CLIArgs -> string`

The former creates the `/p:AltCoverXXX="yyy"` elements for a `dotnet test` invocation as an array of strings, the latter concatenates them, with space separators, into a single command line string.

### `module AltCover.CoverageFormats` (Requires qualified access)

* `ConvertToLcov: XmlDocument -> Stream -> unit` and `public static void ConvertToLcov(XmlDocument xmlDocument, Stream stream)`
* `ConvertToCobertura: XmlDocument -> XDocument` and `public static XDocument ConvertToCobertura(XmlDocument xmlDocument)`

The input is either in NCover for OpenCover format; Cobertura, being XML, is returned as a document, the `lcov` format output is to a stream.

* `ConvertToNCover: IXPathNavigable -> XmlDocument` and `public static XmlDocument ConvertToNCover(IXPathNavigable navigable)`
* `ConvertFromNCover: IXPathNavigable -> string array -> XmlDocument` and `public static XmlDocument ConvertFromNCover(IXPathNavigable navigable, string[] assemblies)`

The conversion is from or to OpenCover format, respectively

* `PostProcess: XDocument -> Ordinal -> unit` and `public static void PostProcess(XDocument document, Ordinal ordinal)` to fill in the summary details in an OpenCover documentbased on the current coverage visit counts, where the `enum`
 `AltCover.CoverageFormats.Ordinal` has values `Offset` for data where the `offset` attributes are present and meaningful for comparison purposes such as computing branch exits, relating sequence and branch point entries, and `SL` where start lines have to be used as a fall back instead
* `FormatFromCoverlet: XDocument -> files:string array -> XDocument` and `public static XDocument FormatFromCoverlet(XDocument document, string[] assemblies) to fill in as many gaps as possible in coverlet's dialect of OpenCover 

## `module AltCover.OpenCoverUtilities` (Requires qualified access)

* `CompressBranching: IXPathNavigable -> bool -> bool -> XmlDocument` and `public static XmlDocument CompressBranching(IXPathNavigable navigable, bool withinSequencePoint, bool sameSpan)`

The input is in OpenCover format; the F# arguments match the C# ones which match the cmdlet names.

## `module AltCover.Xhtml` (Requires qualified access)

* `ConvertToBarChar: IXPathNavigable -> XmlDocument` and `public static XmlDocument ConvertToBarChart(IXPathNavigable navigable)`

The input is in either NCover or OpenCover format

## `module AltCover.XmlUtilities` (Requires qualified access)

* `ToXmlDocument: XDocument -> XmlDocument` and `public static XmlDocument ToXmlDocument(XDocument xDocument)`
* `ToXDocument: XmlDocument -> XDocument` and `public static XDocument ToXDocument(XmkDocument xmlDocument)`