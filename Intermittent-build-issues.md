I occasionally see failures abouyt FxCop dependencies not being found, which then go away when I retry the build.  If you see them, just re-try

One looks like this
```
Project : error : CA0001 : The following error was encountered while reading module 'Fake.DotNet.Cli': Assembly reference cannot be resolved: Fake.DotNet.NuGet, Version=5.23.0.0, Culture=neutral, PublicKeyToken=null.
Project : warning : CA0067 : Directory 'C:\Users\runneradmin\.nuget/packages\microsoft.netframework.referenceassemblies.net472/1.0.3/build/.NETFramework/v4.7.2' was not found.
Writing report to D:\a\altcover\altcover\_Reports\FxCopReport.xml...
```
