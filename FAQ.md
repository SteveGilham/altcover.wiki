**If I use the Quick Start, I get the coverage including the unit test code or a third-party test runner. How do I exclude the unit test related code like this?**

Use the `-e` or `-assemblyExcludeFilter` command line argument (the `/p:AltCoverAssemblyExcludeFilter` MSBuild parameter). to exclude unit test assemblies (or other assemblies in the test stack which depend on the ones you're interested in covering e.g. test adapters).  This stops any visit instrumentation being written, but will still perform any necessary rewriting to link correctly against the instrumented assemblies, and to apply `--callContext` tracking.

**My system under test drags in a large number of other assemblies, so I'm having to use a whole bunch of filter exclusions.  Is there a way to just opt-in an assembly to instrument?**

Yes; from release 6.2.714 filter expressions with a leading `?` are treated as excluding non-matching, so "exclude all strings that don't have substring 'xyzzy'" can be written as "`?xyzzy"`.  With earlier releases, more complicated and fragile expressions using negative lookahead were required like `"^((?!xyzzy).)*$"`, which had problems scaling.

**My system under test invokes some platform specific (possibly native code) libraries that appear in `x86` or `x64` subdirectories, but these aren't carried over into the instrumented code, so running with the instrumented test assembly, the test set fails for not finding them.  How do I fix this?**

The `--inplace` option is probably what you need here; then you can point the unit tests at the instrumented assembly in `$(TargetDir)`. Alternatively, you need a manual copy step between instrumenting and testing.

**What about using AltCover on C++/CLI assemblies?**

The `Mono.Cecil` library used to instrument the assembles does not read the non-IL code in mixed-mode assemblies, and does not write assemblies without the `ILOnly` core flag set.  As the C++/CLI compiler does not reliably set that flag even using the now deprecated `/clr:pure` compiler option, that effectively excludes that language from support.