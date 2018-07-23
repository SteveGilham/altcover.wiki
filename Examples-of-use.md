These are drawn from the AltCover build process, and refer to the [Modes of Operation](https://github.com/SteveGilham/altcover/wiki/Modes-of-Operation) page in places.

## Unit testing the .net framework/mono build 

This is an example of "Instrument now, test later, classic mode", generating NCover format output, with all the coverage data held in memory during the unit test process, and written to the report file as a terminating action of the `NUnit` process
```
C:\projects\altcover\_Binaries\AltCover\Debug+AnyCPU\AltCover.exe  /sn=C:\projects\altcover\Build\SelfTest.snk -s=Adapter -s=Mono -s=\.Recorder -s=Sample -s=nunit -e=Tests -t=System. -t=Sample3\.Class2 /o=./__UnitTestWithAltCover -x=C:\projects\altcover\_Reports\UnitTestWithAltCover.xml
C:\projects\altcover\packages\NUnit.ConsoleRunner.3.8.0\tools\nunit3-console.exe "--noheader" "--labels=All" "--work=." "--result=./_Reports/UnitTestWithAltCoverReport.xml" "C:\projects\altcover\_Binaries\AltCover.Tests\Debug+AnyCPU\__UnitTestWithAltCover\AltCover.Tests.dll" "C:\projects\altcover\_Binaries\AltCover.Tests\Debug+AnyCPU\__UnitTestWithAltCover\Sample2.dll" 
```

## Simple `dotnet test` use
This is an example of "Instrument now, test later, collect coverage after that" mode

```
C:\Program Files\dotnet\dotnet.EXE    C:\projects\altcover\_Binaries\AltCover\Release+AnyCPU\netcoreapp2.0\AltCover.dll --inplace --save -s=Adapter -t "System\." -t "Microsoft\." -x "C:\projects\altcover\_Reports\AltCoverFSharpTypesDotNetCollecter.xml" 
C:\Program Files\dotnet\dotnet.EXE  test  --no-build --configuration Debug sample2.core.fsproj
C:\Program Files\dotnet\dotnet.EXE    C:\projects\altcover\_Binaries\AltCover\Release+AnyCPU\netcoreapp2.0\AltCover.dll Runner --collect -r "C:\projects\altcover\Sample2\_Binaries\Sample2\Debug+AnyCPU\netcoreapp2.0"
```

## Unit testing the .net framework/mono build with the "Runner" option
This is an example of "Instrument now, test later, collect coverage after that" mode

```
```

## Direct MSBuild use

<Project xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <UsingTask TaskName="AltCover.Prepare"   
        AssemblyFile="$(MSBuildThisFileDirectory)../_Packaging/Unpack/tools/netcoreapp2.0/AltCover.dll"/>  
  <UsingTask TaskName="AltCover.Collect"   
        AssemblyFile="$(MSBuildThisFileDirectory)../_Packaging/Unpack/tools/netcoreapp2.0/AltCover.dll"/>  

  <ItemGroup>
    <CallContext Include="0" />
    <CallContext Include="[Fact]" />
  </ItemGroup>
  <Target Name="MSBuildTest">
    <Exec Command="dotnet build $(MSBuildThisFileDirectory)../Sample4/sample4.core.fsproj" />
    <AltCover.Prepare 
      InputDirectory="$(MSBuildThisFileDirectory)../Sample4/_Binaries/Sample4/Debug+AnyCPU/netcoreapp2.0"  
      OutputDirectory="$(MSBuildThisFileDirectory)../Sample4/_Binaries/Sample4/Debug+AnyCPU/netcoreapp2.0/__Saved$([System.DateTime]::UtcNow.ToString().Replace(':','-').Replace('/','-').Replace(' ','+'))"  
      XmlReport="$(MSBuildThisFileDirectory)../_Reports/MSBuildTest.xml"
      CallContext="@(CallContext)"
      />  
    <Exec Command="dotnet test --no-build $(MSBuildThisFileDirectory)../Sample4/sample4.core.fsproj" />
    <AltCover.Collect 
      RecorderDirectory="$(MSBuildThisFileDirectory)../Sample4/_Binaries/Sample4/Debug+AnyCPU/netcoreapp2.0"   
      />  
  </Target>
</Project>
```