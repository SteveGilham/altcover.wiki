The first version, in release 3.5.580 and later, is part of the original c.2010 work, using GTK#, to show what's in your NCover or OpenCover format output.

![GTK#-based visualizer](images/Screenshot-GTK.png)

A GTK+3/.net core based version was added in release 4.0.618; it's a straight port of (shares much of its code with, with mostly minor GTK API changes from) the original.

![GTK3-based visualizer](images/Screenshot-GTK3.png)

## User Guide

Here's the simple naming of parts

![Annotated](images/Annotated.png)

The tool-bar items are stock GTK, including the recently accessed list drop-down as part of the file open button.  The Refresh option is there for reloading the file you're currently examining e.g. after doing another test run. Unfortunately, the APIs aren't there to restrict the font chooser to monospace fonts, so choose wisely (the default is "Monospace Normal 10" to select the default monospace font).

The tree view opens with just the nodes for the assemblies in the coverage file.  Drill down to the method of interest and double-click to load the appropriate source file.

The source is rendered by default in silver-on-white; covered sequence-points for the complete file are then painted a dark grey on pale green (from the starting line and column to the ending ones, wrapping across lines as required), and then uncovered code is painted in red-on-white.  This approach ensures that the uncovered code is shown explicitly and is not obscured when some of the line, or a multi-line enclosing sequence point, happens to be covered : it's the unflattering view for engineers, rather than the sea of green for managers.

If the coverage file contains branch information, then an icon is shown in the left margin, in red-on-white for uncovered, black-on-yellow for partial coverage and black-on-pale green for complete coverage, with the details in tool-tip text for that icon.

Configuration information -- screen size and location, recently accessed list, source font -- is stored in the registry (or the Mono file-based equivalent on non-Windows platforms) under `HKCU\SOFTWARE\AltCover\Visualizer`; the newer version uses an XML config file `$(Environment.SpecialFolder.ApplicationData)/.altcover/Visualizer.xml`

Command-line option `-r` clears the existing recent file list; `-g` clears the existing stored size and location.

## Sneak Peek
An AvaloniaUI based dotnet version.  Very definitely work-in-progress : colouring the text is the big rock still remaining.

![GTK#-based visualizer](images/Screenshot-Avalonia.png)

