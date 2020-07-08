A stand-alone GUI application to show what's in your NCover or OpenCover format output.

The first version, a Framework/Mono executable, launched in release 3.5.580, and was part of the original c.2010 work, using GTK#, 

![GTK#-based visualizer](images/Screenshot-GTK.png)

A GTK+3/.net core based version was added in release 4.0.618; it's a straight port of (shares much of its code with, with mostly minor GTK API changes from) the original.  Now in release 7.1.780, this has been replaced with a version based on the AvaloniaUI cross-platform toolkit

![Avalonia-based visualizer](images/Screenshot-Avalonia.png)

## User Guide

Here's the simple naming of parts

![Annotated](images/Annotated.png)

The tool-bar items are stock GTK in the GTK version, including the recently accessed list drop-down as part of the file open button.  The Refresh option is there for reloading the file you're currently examining e.g. after doing another test run. Unfortunately, the APIs aren't there to restrict the GTK font chooser to monospace fonts, so choose wisely (the default is "Monospace Normal 10" to select the default monospace font) -- AvaloniaUI currently does not offer a font selection dialog, so stays with the default.

The tree view opens with just the node for the coverage file shown.  Drill down to the method of interest and double-click to load the appropriate source file.

![Annotated v6.6 - icons](images/Annotation66.png)

This shows the virtual groupings for modules (classes that only contain classes, so have no presence in the XML reports) and for properties (`get_` and/or `set_`), and separately the grouping icon for events (`add_` and/or `remove_`); also where a type is just a function (i.e. only has an `Invoke` method), the separate icon for that.

### Colouring

A painter's algorithm approach is used -- first the whole source file is drawn, then the covered sections, then the un-covered ones, and finally any special cases.  This approach ensures that the uncovered code is shown explicitly and is not obscured when some of the line, or a multi-line enclosing sequence point, happens to be covered : it's the unflattering view for engineers, rather than the sea of green for managers.

If the coverage file contains branch information, then an icon is shown in the left margin, in red-on-white for uncovered, black-on-yellow for partial coverage and black-on-pale green for complete coverage, with the details in tool-tip text for that icon.

#### Avalonia UI 

The source is rendered by default in grey-on-whitesmoke; covered sequence-points are painted a medium blue, and then uncovered code is painted in crimson.

With the `--showstatic` option, normally ignored code like auto-properties is shown in the report, and if not covered will appear as black, and with the `--showGenerated` option other code marked as `[GeneratedCode]` or `[CompilerGenerated]` shows as gold if not covered.

![Annotated v6.6 - static and generated code](images/Annotation66a.png)

#### GTK

The source is rendered by default in silver-on-white; covered sequence-points are painted a dark grey on pale green, and then uncovered code is painted in red-on-white.

With the `--showstatic` option, normally ignored code like auto-properties is shown in the report, and if not covered will appear as inverted colour, and with the `--showGenerated` option other code marked as `[GeneratedCode]` or `[CompilerGenerated]` shows as a yellow background if not covered.

![Annotated v6.6 - static and generated code](images/Annotation66b.png)

For purposes of demonstration, one test method has been manually decorated with the `[GeneratedCode]` attribute; if the system under test uses code generation, marking it as such should be standard practice.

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
Font names can be manually edited in as an unsupported operation; if the `<Font />` tag doesn't exist, insert it ahead of `<Geometry />`.

Command-line option `-r` clears the existing recent file list; `-g` clears the existing stored size and location.

## Obsoleted

A GTK+3/.net core based version was added in release 4.0.618; it's a straight port of (shares much of its code with, with mostly minor GTK API changes from) the original.

![GTK3-based visualizer](images/Screenshot-GTK3.png)

The code is still built, just not bundled for release.

_**NOTE**_ if this version of the program crashes when trying to open the `Open...` menu item, this probably means that the GTK3 environment isn't 100% set up.  For the GTK3 visualizer, at v6.7 `--schemadir[=path]` sets or clears an application-level `GSETTINGS_SCHEMA_DIR` value, otherwise, manually, set environment variable `GSETTINGS_SCHEMA_DIR` to the path of the folder containing the GTK settings file `gschemas.compiled` e.g. 
```
$env:GSETTINGS_SCHEMA_DIR="C:\msys64\mingw64\share\glib-2.0\schemas"
```

