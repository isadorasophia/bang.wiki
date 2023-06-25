When profiling and looking for areas of improvements, we ended up going for a metadata-based code generation of the components. When using Bang, it expects that an implementation exists somewhere in your game of `ComponentsLookup`. 

This maps each component to an **index**, used when storing components in your entities, [see example](https://github.com/isadorasophia/neocityexpress/blob/074d314d0893553f76ed0a2e240ae572c59717f3/src/LDGame/Generated/EntityExtensions.cs#L1036C5-L1036C73).

The generator that I use for **Murder** works more or less like this:
```csproj
<!-- Generate files! -->
<Target Name="GenerateFiles" AfterTargets="PostBuildEvent" Condition="'$(Generated)' != 'true' And '$(Configuration)' == 'Debug' And '$(SkipGenerator)' != true">
  <Exec Command="$(OutputPath)Generator -buildWithBinaries '$(MSBuildProjectDirectory)' '$(MSBuildProjectDirectory)\$(OutDir)' $(AssemblyName)" Condition="'$(OS)' != 'WINDOWS_NT'" />
  <Exec Command="$(OutputPath)Generator.exe -buildWithBinaries '$(MSBuildProjectDirectory)' '$(MSBuildProjectDirectory)\$(OutDir)' $(AssemblyName)" Condition="'$(OS)' == 'WINDOWS_NT'" />

  <!-- After generating these files, build the project again with the generated specs. -->
  <MSBuild Projects="$(MSBuildProjectFile)" Properties="Generated=true" />
</Target>
```

...which scans all your assemblies and generate the components information according to metadata into a `<your-game-src>\Generated\EntityExtensions.cs` file.