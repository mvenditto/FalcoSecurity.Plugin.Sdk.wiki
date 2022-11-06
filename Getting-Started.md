# Creating a new Falco plugin project
## Prerequisites
To build and test your .NET Falco plugins you'll need a Linux host
(machine, vm or container) with:
  - Falco (see how to [Install](https://falco.org/docs/getting-started/installation/))
  - NET 6+ SDK (and runtime) to build and host the plugin itself

## Create a new project
  1. install the `falcoplugin` [template](https://www.nuget.org/packages/Falco.Plugin.Sdk.Template/1.0.0)
  2. create a new project `dotnet new falcoplugin`

## Create a new Project manually

  1. Clone this repo
  2. Create a new NET 6 **Library** project
  3. Add [DNNE](https://www.nuget.org/packages/DNNE) NuGet package
  4. Add Project references to if you cloned the repo:
     - Falco.Plugin.Sdk
     - Falco.Plugin.Sdk.Generators

     OR

     add the NuGet packages:
     - Falco.Plugin.Sdk.Generators
     - Falco.Plugin.Sdk
   
## Update the **.csproj** 
#### Add DNNE configuration:
```xml
<PropertyGroup>
  <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  <EnableDynamicLoading>true</EnableDynamicLoading> 
  <DnneAddGeneratedBinaryToProject>true</DnneAddGeneratedBinaryToProject>
  <DnneNativeBinaryName>plugin_native</DnneNativeBinaryName>
</PropertyGroup>
```
#### Make sure `Falco.Sdk.Plugin.Generators` is referenced as a **Source generator**
```xml
<ProjectReference 
  Include="..\Falco.Plugin.Sdk.Generators\Falco.Plugin.Sdk.Generators.csproj" 
  OutputItemType="Analyzer" 
  ReferenceOutputAssembly="false" />
```
#### The full **csproj** will look something like this:
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
	<AllowUnsafeBlocks>true</AllowUnsafeBlocks>
	<EnableDynamicLoading>true</EnableDynamicLoading>
	<DnneAddGeneratedBinaryToProject>true</DnneAddGeneratedBinaryToProject>
	<DnneNativeBinaryName>plugin_native</DnneNativeBinaryName>
    <PublishSingleFile>true</PublishSingleFile>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="DNNE" Version="1.0.32" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="..\Falco.Plugin.Sdk.Generators\Falco.Plugin.Sdk.Generators.csproj" OutputItemType="Analyzer" ReferenceOutputAssembly="false" />
    <ProjectReference Include="..\Falco.Plugin.Sdk\Falco.Plugin.Sdk.csproj" />
  </ItemGroup>
</Project>
```
## Implement the plugin
see the [Dummy Plugin](https://github.com/mvenditto/Falco.Plugin.Sdk/wiki/Dummy-counter-plugin) example for a detailed walktrough.