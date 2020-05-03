# F# core API v7.x

## Basic types

By linking to `AltCover.exe` (`.dll` for .net core) all AltCover operations may be driven programmatically in-process.   This part of the API is available in all variants of the AltCover NuGet package.

The equivalent types are also exposed in the `Fake` build process integration assembly `AltCover.Fake.DotNet.Testing.AltCover.dll`, in a separate namespace, for driving AltCover through its command line or through `dotnet test`.

### `module AltCover.Primitive`
This module is declared `[<RequireQualifiedAccess>]`

This module contains the weakly-typed, all strings, data structures in the style of Fake

Detailed API documentation is [presented here](AltCover/Primitive-apidoc)

### `module AltCover.TypeSafe`
This module is declared `[<RequireQualifiedAccess>]`

This module contains the strongly-typed equivalents of the former.

Detailed API documentation is [presented here](AltCover/TypeSafe-apidoc)

### `module AltCover.FSApi` (Requires qualified access)

This contains wrappers for the above types to allow for future evolution -- one member of a discriminated union can be obsoleted without causing the whole type to fall into disarray (as is the case with obsoleting a field in a record) -- and other helpers.

Detailed API documentation is [presented here](AltCover/Api-apidoc) and [here](AltCover/ApiExtension-apidoc).

### `module AltCover.Api` (Requires qualified access)

This contains the core API methods that correspond to the commands (default, `Runner`, `ImportModule` and two different takes on `Version`)
Detailed API documentation is [presented here](AltCover/CoreApi-apidoc#) .

# C# core API

The API is extended with a C# equivalent in `AltCover.CSApi.dll`.  The C#-style API documentation is [here](AltCover.CSApi/AltCover.CSApi-apidoc).  This functionality is present in the `AltCover.Api` nuget package.