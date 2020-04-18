# F# core API v7.x

## Basic types

In `AltCover.exe` (`.dll` for .net core) we find the descriptions of the basic tasks; this part of the API is available in all variants of the AltCover NuGet package, even if in .net core scenarios, `AltCover.dll` may not be suitably located for the automagic linking to dependencies in the NuGet cache.

The core parameters types are also exposed in the `Fake` build process integration assembly `AltCover.Fake.DotNet.Testing.AltCover.dll`, in a separate namespace.

### `module AltCover.Primitive` or `AltCoverFake.DotNet.Testing.Primitive` (Requires qualified access)
This module contains the weakly-typed, all strings, data structures in the style of Fake

```
[<NoComparison>]
type CollectParameters =
  {RecorderDirectory: String;
   WorkingDirectory: String;
   Executable: String;
   LcovReport: String;
   Threshold: String;
   Cobertura: String;
   OutputFile: String;
   CommandLine: String seq;
   ExposeReturnCode : bool;
   SummaryFormat : String;
}
  static member Create() : CollectParameters
```
`Create()` returns an instance with all values empty and `ExposeReturnCode` is `true`.
Fields that are not applicable to the use case or platform are silently ignored.

```
[<NoComparison>]
type PrepareParameters =
  { InputDirectories : String seq
    OutputDirectories : String seq
    SymbolDirectories : String seq
    Dependencies : String seq
    Keys : String seq
    StrongNameKey : String
    XmlReport : String
    FileFilter : String seq
    AssemblyFilter : String seq
    AssemblyExcludeFilter : String seq
    TypeFilter : String seq
    MethodFilter : String seq
    AttributeFilter : String seq
    PathFilter : String seq
    CallContext : String seq
    OpenCover : bool
    InPlace : bool
    Save : bool
    Single : bool
    LineCover : bool
    BranchCover : bool
    CommandLine : String seq
    ExposeReturnCode : bool
    SourceLink : bool
    Defer : bool
    LocalSource : bool
    VisibleBranches : bool
    ShowStatic : string
    ShowGenerated : bool }

  static member Create() : PrepareParameters
```
`Create()` returns an instance that has all empty or `false` fields except `ExposeReturnCode`, `OpenCover`, `InPlace` and `Save` are `true`, and `ShowStatic` is `-`
Fields that are not applicable to the use case or platform are silently ignored.

```
[<NoComparison; NoEquality>]
type Logging =
  {Info: String -> unit;
   Warn: String -> unit;
   Error: String -> unit;
   Echo: String -> unit;}
   static member Create() : Logging
```
`Create()` returns an instance that just discards all strings input.  For your particular use, direct message severities appropriately.  `Echo` is used to echo the synthetic command line in case of inconsistent inputs.

### `module AltCover.TypeSafe` or `AltCoverFake.DotNet.Testing.TypeSafe` (Requires qualified access)
This module contains the strongly-typed equivalents of the former.  All these types are `[<NoComparison>]`

#### Files and directories

```
type FilePath =
  | Tool of String  // a name
  | FilePath of String // expands to a full path
  | FInfo of FileInfo
  | NoFile
  member self.AsString() : string

type FilePaths =
  | FilePaths of FilePath seq
  | NoPaths
  member self.AsStrings() : string seq  

type DirectoryPath =
  | DirectoryPath of String
  | DInfo of DirectoryInfo
  | NoDirectory
  member self.AsString() : string

type DirectoryPaths =
  | DirectoryPaths of DirectoryPath seq
  | NoDirectories
  member self.AsStrings() : string seq  
```

#### Test Application Command line
```
type CommandArgument =
  | CommandArgument of String
  member self.AsString() : string 
type Command =
  | Command of CommandArgument seq
  | NoCommand
  member self.AsStrings() : string seq
```

#### Coverage threshold
```
type Threshold =
  | Threshold of uint8
  | NoThreshold
  member self.AsString() : string
```

#### Yes/No flags
```
type Flag =
  | Set // true
  | Clear // false
  | Flag of bool // whatever the bool is
  member self.AsBool() : bool
```

#### Filters
```
type FilterItem =
  | FilterItem of Regex
  | IncludeItem of Regex
  | Raw of String
  member self.AsString() : string

type Filters =
  | Filters of FilterItem seq
  | Unfiltered
  member self.AsStrings() : string seq  
```

#### Call tracking
```
type ContextItem =
  | CallItem of String
  | TimeItem of uint8
  member self.AsString() : string

type Context =
  | Context of ContextItem seq
  | NoContext
  member self.AsStrings() : string seq  
```

#### Display formats
```
type SummaryFormat =
  | Default // No TeamCity
  | R // TeamCity bRanch only
  | B // TeamCity Block only
  | RPlus // TeamCity bRanch plus default
  | BPlus // TeamCity Block plus default
  member self.AsString() : string

type StaticFormat =
  | Default // Don't include
  | Show // include with negative visit count if unvisited
  | ShowZero // include with zero visit count if unvisited
  member self.AsString() : string
```

#### Parametery types
```
type CollectParameters =
  { RecorderDirectory : DirectoryPath
    WorkingDirectory : DirectoryPath
    Executable : FilePath
    LcovReport : FilePath
    Threshold : Threshold
    Cobertura : FilePath
    OutputFile : FilePath
    CommandLine : Command
    ExposeReturnCode : Flag
    SummaryFormat : SummaryFormat }
  static member Create() =
    { RecorderDirectory = NoDirectory
      WorkingDirectory = NoDirectory
      Executable = NoFile
      LcovReport = NoFile
      Threshold = NoThreshold
      Cobertura = NoFile
      OutputFile = NoFile
      CommandLine = NoCommand
      ExposeReturnCode = Set
      SummaryFormat = SummaryFormat.Default }
```
and
```
type PrepareParameters =
  { InputDirectories : DirectoryPaths
    OutputDirectories : DirectoryPaths
    SymbolDirectories : DirectoryPaths
    Dependencies : FilePaths
    Keys : FilePaths
    StrongNameKey : FilePath
    XmlReport : FilePath
    FileFilter : Filters
    AssemblyFilter : Filters
    AssemblyExcludeFilter : Filters
    TypeFilter : Filters
    MethodFilter : Filters
    AttributeFilter : Filters
    PathFilter : Filters
    CallContext : Context
    OpenCover : Flag
    InPlace : Flag
    Save : Flag
    Single : Flag
    LineCover : Flag
    BranchCover : Flag
    CommandLine : Command
    ExposeReturnCode : Flag
    SourceLink : Flag
    Defer : Flag
    LocalSource : Flag
    VisibleBranches : Flag
    ShowStatic : StaticFormat
    ShowGenerated : Flag }
  static member Create() =
    { InputDirectories = NoDirectories
      OutputDirectories = NoDirectories
      SymbolDirectories = NoDirectories
      Dependencies = NoPaths
      Keys = NoPaths
      StrongNameKey = NoFile
      XmlReport = NoFile
      FileFilter = Unfiltered
      AssemblyFilter = Unfiltered
      AssemblyExcludeFilter = Unfiltered
      TypeFilter = Unfiltered
      MethodFilter = Unfiltered
      AttributeFilter = Unfiltered
      PathFilter = Unfiltered
      CallContext = NoContext
      OpenCover = Set
      InPlace = Set
      Save = Set
      Single = Clear
      LineCover = Clear
      BranchCover = Clear
      CommandLine = NoCommand
      ExposeReturnCode = Set
      SourceLink = Clear
      Defer = Clear
      LocalSource = Clear
      VisibleBranches = Clear
      ShowStatic = StaticFormat.Default
      ShowGenerated = Clear }
```

### `module AltCover.FSApi` (Requires qualified access)

This contains wrappers for the above types to allow for future evolution -- one member of a discriminated union can be obsoleted without causing the whole type to fall into disarray (as is the case with obsoleting a field in a record).

```
type ValidatedCommandLine =
  {
    Command: string list
    Errors: string array
  }
  with override self.ToString()

[<NoComparison>]
type CollectParameters =
  | Primitive of Primitive.CollectParameters
  | TypeSafe of TypeSafe.CollectParameters
  ...
  member Validate : bool -> string array
  member WhatIf : bool -> ValidatedCommandLine
  member RecorderDirectory : unit -> String
  member WorkingDirectory : unit -> String
  member Executable : unit -> String
  member LcovReport : unit -> String
  member Threshold : unit -> String
  member Cobertura : unit -> String
  member OutputFile : unit -> String
  member CommandLine : unit -> String seq
  member ExposeReturnCode : unit -> bool
  member SummaryFormat : unit -> String
```
`Validate` does simple checking of the arguments without causing any changes to the system; set the input argument `true` if the Prepare step has already run (and there should be instrumented code the `RecorderDirectory`; returns all the problems that the application command-line could report, so empty is success.
The other members are simple properties reading the values from the contained instance; null strings will be retrurned as null, but null sequences will be returned as empty ones.
Fields that are not applicable to the use case or platform are silently ignored.
`WhatIf` compiles the effective command-line and the result of `Validate`

```
[<ExcludeFromCodeCoverage; NoComparison>]
type PrepareParameters =
  | Primitive of Primitive.PrepareParameters
  | TypeSafe of TypeSafe.PrepareParameters
  ...
  member Validate : unit -> string array
  member WhatIf : unit -> ValidatedCommandLine
  member InputDirectories : unit -> String list
  member OutputDirectories : unit -> String list
  member SymbolDirectories : unit -> String list
  member Dependencies : unit -> String list
  member Keys : unit -> String list
  member StrongNameKey : unit -> String
  member XmlReport : unit -> String
  member FileFilter : unit -> String list
  member AssemblyFilter : unit -> String list
  member AssemblyExcludeFilter : unit -> String list
  member TypeFilter : unit -> String list
  member MethodFilter : unit -> String list
  member AttributeFilter : unit -> String list
  member PathFilter : unit -> String list
  member CallContext : unit -> String list
  member OpenCover : unit -> bool
  member InPlace : unit -> bool
  member Save : unit -> bool
  member Single : unit -> bool
  member LineCover : unit -> bool
  member BranchCover : unit -> bool
  member CommandLine : unit -> String seq
  member ExposeReturnCode : unit -> bool
  member SourceLink : unit -> bool
  member Defer : unit -> bool
  member LocalSource : unit -> bool
  member VisibleBranches : unit -> bool
  member ShowStatic : unit -> string
  member ShowGenerated : unit -> bool
```  
`Validate` does simple checking of the arguments without causing any changes to the system; returns all the problems that the application command-line could report, so empty is success.
The other members are simple properties reading the values from the contained instance; null strings will be retrurned as null, but null sequences will be returned as empty ones.
Fields that are not applicable to the use case or platform are silently ignored.
`WhatIf` compiles the effective command-line and the result of `Validate`

```
[<NoComparison; NoEquality>]
type Logging =
  | Primitive of Primitive.Logging
  ...
  static member Create() : Logging
  static member ActionAdapter: Action<String> -> (String -> unit)
  member Error : unit -> (String -> unit)
  member self.Warn : unit -> (String -> unit)
  member self.Echo : unit -> (String -> unit)
  member self.Info : unit -> (String -> unit)
```  
`Create()` returns a pure sink instance; `ActionAdapter` is a helper for C# use, and the others just return from the underlying structure.

### `module AltCover.Api` (Requires qualified access)

This contains the core API methods

* `Prepare : FSApi.PrepareParams -> FSApi.Logging -> int`
* `Collect : FSApi.CollectParams -> FSApi.Logging -> int`
* `ImportModule : unit -> string`
* `Version : unit -> string`

where `int` results are 0 for success and otherwise for failure (this would be the return code of the operation if run as a command-line function)

The following types in the whole of the rest of the page are in assemblies only present in the `altcover.api` package

# C# core API

## F# defined types 

For C# programmers, the `ValidatedCommandLine` type has an interface that can be treated as 
```
	public IEnumerable<string> Command { get; }
        public string[] Errors { get; }
        public override string ToString()
```

## Basic Types

In `AltCover.CSApi.dll`, provides the equivalents of the above

### `namespace AltCover.Parameters`

```
    public interface ICollectArgs
    {
        string RecorderDirectory { get; }
        string WorkingDirectory { get; }
        string Executable { get; }
        string LcovReport { get; }
        string Threshold { get; }
        string Cobertura { get; }
        string OutputFile { get; }
        bool ExposeReturnCode { get; } // new at v5.1
        string SummaryFormat { get; } // new at v5.2
        string[] CommandLine { get; }

        FSApi.CollectParams ToParameters();

        string[] Validate(bool afterPreparation);
        ValidatedCommandLine WhatIf(bool afterPreparation); // new at 6.7
    }


    public interface IPrepareArgs
    {
        string InputDirectory { get; } // string[]  InputDirectories { get; } at v6.0
        string OutputDirectory { get; } // string[]  OutputDirectories { get; } at v6.0
        string[] SymbolDirectories { get; }
        string[] Dependencies { get; }
        string[] Keys { get; }
        string StrongNameKey { get; }
        string XmlReport { get; }
        string[] FileFilter { get; }
        string[] AssemblyFilter { get; }
        string[] AssemblyExcludeFilter { get; }
        string[] TypeFilter { get; }
        string[] MethodFilter { get; }
        string[] AttributeFilter { get; }
        string[] PathFilter { get; }
        string[] CallContext { get; }

        bool OpenCover { get; }
        bool InPlace { get; }
        bool Save { get; }
        bool Single { get; }
        bool LineCover { get; }
        bool BranchCover { get; }
        bool ExposeReturnCode { get; } // new at 5.1
        bool SourceLink { get; } // new at 5.1
        bool Defer { get; } // new at 5.3
        bool LocalSource { get; } // new at 6.1
        bool VisibleBranches { get; } // new at 6.2
        string ShowStatic { get; } // new at 6.6
        bool ShowGenerated { get; } // new at 6.6

        string[] CommandLine { get; }

        FSApi.PrepareParams ToParameters();

        string[] Validate();
        ValidatedCommandLine WhatIf(); //new at v6.7
    }

    public interface ILogArgs
    {
        Action<String> Info { get; }
        Action<String> Warn { get; }
        Action<String> Error { get; }
        Action<String> Echo { get; }

        FSApi.Logging ToParameters();
    }

    public interface ICLIArg
    {
        bool Force { get; }
    }

    public interface ICLIArg2 : ICLIArg // new at v5.1
    {
        bool FailFast { get; }
    }

    public interface ICLIArg3 : ICLIArg2 // new at v5.2
    {
        string ShowSummary { get; }
    }
```
### `namespace AltCover.Parameters.Primitive`

Provides default implementations
```
    public interface CollectArgs : ICollectArgs
    {
        public string RecorderDirectory { get; set; }
        public string WorkingDirectory { get; set; }
        public string Executable { get; set; }
        public string LcovReport { get; set; }
        public string Threshold { get; set; }
        public string Cobertura { get; set; }
        public string OutputFile { get; set; }
        public bool ExposeReturnCode { get; set; } // new at v5.1
        public string SummaryFormat { get; set; } // new at v5.2
        public string[] CommandLine { get; set; }

        public FSApi.CollectParams ToParameters();

        public string[] Validate(bool afterPreparation);
        public ValidatedCommandLine WhatIf(bool afterPreparation); // new at 6.7

        public static CollectArgs Create();      
    }


    public interface PrepareArgs : IPrepareArgs
    {
        public string InputDirectory { get; set; } // public string[] InputDirectories { get; set; } at v6.0
        public string OutputDirectory { get; set; } // public string[] OutputDirectory { get; set; } at v6.0
        public string[] SymbolDirectories { get; set; }
        public string[] Dependencies { get; set; }
        public string[] Keys { get; set; }
        public string StrongNameKey { get; set; }
        public string XmlReport { get; set; }
        public string[] FileFilter { get; set; }
        public string[] AssemblyFilter { get; set; }
        public string[] AssemblyExcludeFilter { get; set; }
        public string[] TypeFilter { get; set; }
        public string[] MethodFilter { get; set; }
        public string[] AttributeFilter { get; set; }
        public string[] PathFilter { get; set; }
        public string[] CallContext { get; set; }

        public bool OpenCover { get; set; }
        public bool InPlace { get; set; }
        public bool Save { get; set; }
        public bool Single { get; set; }
        public bool LineCover { get; set; }
        public bool BranchCover { get; set; }
        public bool ExposeReturnCode { get; set; } // new at 5.1
        public bool SourceLink { get; set; } // new at 5.1
        public bool Defer { get; set; } // new at 5.3
        public bool LocalSource { get; set; } // new at 6.1  
        public bool VisibleBranches { get; set; } // new at 6.2  
        public string ShowStatic { get; set; } // new at 6.6
        public bool ShowGenerated { get; set; } // new at 6.6

        public string[] CommandLine { get; set; }

        public FSApi.PrepareParams ToParameters();

        public string[] Validate();
        public ValidatedCommandLine WhatIf(); // new at 6.7

        public static PrepareArgs Create();        
    }

    public interface LogArgs : ILogArgs
    {
        public Action<String> Info { get; set; }
        public Action<String> Warn { get; set; }
        public Action<String> Error { get; set; }
        public Action<String> Echo { get; set; }

        public FSApi.Logging ToParameters();

        public static LogArgs Create();
    }

    public class CLIArgs : ICLIArg3 // new at v5.2 (as ICLIArg2 at v5.1, ICLIArg at v5.0)
    {
        public bool Force { get; set; }
        public bool FailFast { get; set; } // new at v5.1
        public string ShowSummary { get; set; } // new at v5.2
    }
```
The `Create()` methods return instances with all values empty, false or pure sink functions as approptiate to their type.

### `public static class AltCover.CSApi`

* `public static int Prepare(IPrepareArgs p, ILogArgs l)`
* `public static int Collect(ICollectArgs c, ILogArgs l)`
* `public static string ImportModule()`
* `public static string Version()`
* `public static string ToTestArguments(IPrepareArgs p, ICollectArgs c, ICLIArg force)`
* `public static string[] ToTestArgumentList(PrepareArgs p, CollectArgs c, ICLIArg force)`