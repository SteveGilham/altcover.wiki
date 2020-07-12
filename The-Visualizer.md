A stand-alone GUI application to show what's in your NCover or OpenCover format output.

This is provided as a `dotnet` global tool in the `altcover.visualizer` package, which from release 7.1.780 is based on the AvaloniaUI cross-platform toolkit

![Avalonia-based visualizer](images/Screenshot-Avalonia.png)

and also, as the legacy original Framework/Mono+GTK# executable that derives from the original c.2010 work, provided in the `altcover` package.

![GTK#-based visualizer](images/Screenshot-GTK.png)

[A GTK+3/.net core based version](#obsoleted) was added in release 4.0.618; but this is now considered obsolete

## User Guide

Here's the simple naming of parts

![Annotated](images/Annotated.png)

The recently accessed list is a drop-down for quick access to coverage files of current interest.  The Refresh option is there for reloading the file you're currently examining e.g. after doing another test run.

The tree view opens with just the node for the coverage file shown.  Drill down to the method of interest and double-click to load the appropriate source file.

The tree view shows the structure of the assemblies in the report, including virtual groupings for modules (classes that only contain classes, so have no presence in the XML reports), (as seen in the inset) for properties (`get_` and/or `set_`), and for events (`add_` and/or `remove_`).  Also where a type is just a function (i.e. only has an `Invoke` method), there is separate icon for that.

### Colouring

A painter's algorithm approach is used -- first the whole source file is drawn, then the covered sections, then the un-covered ones, and finally any special cases.  This approach ensures that the uncovered code is shown explicitly and is not obscured when some of the line, or a multi-line enclosing sequence point, happens to be covered : it's the unflattering view for engineers, rather than the sea of green for managers.

If the coverage file contains branch information, then an icon is shown in the left margin, in red-on-white for uncovered, black-on-yellow for partial coverage and black-on-pale green for complete coverage, with the details in tool-tip text for that icon.

#### Avalonia UI 

The source is rendered by default in grey-on-whitesmoke; covered sequence-points are painted a medium blue, and then uncovered code is painted in crimson.

With the `--showstatic` option, normally ignored code like auto-properties is shown in the report, and if not covered will appear as black, and with the `--showGenerated` option other code marked as `[GeneratedCode]` or `[CompilerGenerated]` shows as gold if not covered.

![Annotated v6.6 - static and generated code](images/Annotation66a.png)

For purposes of demonstration, one test method here has been manually decorated with the `[GeneratedCode]` attribute; if the system under test uses code generation, marking it as such should be standard practice.

#### GTK

As it makes use of a more mature toolkit, this version of the visualizer offers some extra functionality.

* a choice of the font for source display, with an extra toolbar icon to open a font selection dialog : unfortunately, the APIs aren't there to restrict the GTK font chooser to monospace fonts, so choose wisely (the default is "Monospace Normal 10")
* the ability to colour background as well as foreground for formatted text
* more standard widgets (like the all in one open file dialog  + dropdown list button, and toolbar buttons with built-in stock icons for standardised operations)

The source is rendered by default in grey-on-whitesmoke; covered sequence-points are painted a medium blue on pale green, and then uncovered code is painted in red-on-white.

With the `--showstatic` option, normally ignored code like auto-properties is shown in the report, and if not covered will appear as white smoke on black, and with the `--showGenerated` option other code marked as `[GeneratedCode]` or `[CompilerGenerated]` shows as grey on gold if not covered.

![Annotated v6.6 - static and generated code](images/Annotation66b.png)

### Configuration

Configuration information -- screen size and location, recently accessed list, source font -- is stored in the registry (or the Mono file-based equivalent on non-Windows platforms) under `HKCU\SOFTWARE\AltCover\Visualizer`; the newer version uses an XML config file `$(Environment.SpecialFolder.ApplicationData)/.altcover/Visualizer.xml` whose content looks like

```
<?xml version="1.0" encoding="utf-8"?>
<AltCover.Visualizer>
  <CoveragePath>...folder of last coverage file opened...</CoveragePath>
  <Font>...font name...</Font>
  <Geometry x="###" y="###" width="###" height="###" />
  <RecentlyOpened>...file...</RecentlyOpened>
  <RecentlyOpened>...file...</RecentlyOpened>
...
</AltCover.Visualizer>
```
Font names in the format "font-face" (e.g. `<Font>Fira Code</Font>`) can be manually edited in as an unsupported operation; if the `<Font />` tag doesn't exist, insert it ahead of `<Geometry />`.

Command-line option `-r` clears the existing recent file list; `-g` clears the existing stored size and location.

## Obsoleted

A GTK+3/.net core based version was added in release 4.0.618; it's a straight port of (shares much of its code with, with just GTK API changes from) the original.

![GTK3-based visualizer](images/Screenshot-GTK3.png)

The code is still built, just not bundled for release.

_**NOTE**_ if this version of the program crashes when trying to open the `Open...` menu item, this probably means that the GTK3 environment isn't 100% set up.  For the GTK3 visualizer, at v6.7 `--schemadir[=path]` sets or clears an application-level `GSETTINGS_SCHEMA_DIR` value, otherwise, manually, set environment variable `GSETTINGS_SCHEMA_DIR` to the path of the folder containing the GTK settings file `gschemas.compiled` e.g. 
```
$env:GSETTINGS_SCHEMA_DIR="C:\msys64\mingw64\share\glib-2.0\schemas"
```

