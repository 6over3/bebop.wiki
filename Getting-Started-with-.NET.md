# Supported Runtimes 
- .NET Framework 4.7.2
- .NET Framework 4.8
- .NET Core 3.1
- .NET 5

# Install the Runtime
To install the Bebop .NET runtime you can use the following command in the Package Manager Console:

```
Install-Package bebop
```
| Package                                        | NuGet Stable                                                                                | Downloads                                                                                    |
| :--------------------------------------------- | :------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------- |
| [bebop](https://www.nuget.org/packages/bebop/) | [![bebop](https://img.shields.io/nuget/v/bebop.svg)](https://www.nuget.org/packages/bebop/) | [![bebop](https://img.shields.io/nuget/dt/bebop.svg)](https://www.nuget.org/packages/bebop/) |

# Install the Compiler Tools
To install the Bebop Compiler tools you can use the following command in the Package Manager Console:

```
Install-Package bebop-tools
```
| Package                                                    | NuGet Stable                                                                                                  | Downloads                                                                                                      |
| :--------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------- |
| [bebop-tools](https://www.nuget.org/packages/bebop-tools/) | [![bebop-tools](https://img.shields.io/nuget/v/bebop-tools.svg)](https://www.nuget.org/packages/bebop-tools/) | [![bebop-tools](https://img.shields.io/nuget/dt/bebop-tools.svg)](https://www.nuget.org/packages/bebop-tools/) |

# Configuring the Compiler Tools

Inside of your project file add a new `ItemGroup`

```
<ItemGroup>
  <Bebop Include="**/*.bop" OutputDir="./Models/" OutputFile="IpcModels.g.cs" Generator="cs" Namespace="RainwayIPC.Models" />
</ItemGroup>
```

When the `<Bebop>` item group is present in your project all schemas that match the provided `Include` path are compiled in accordance with the output parameters defined whenever you build your project (meaning that schema changes reflect immediately in your project.)

Any issues encountered while compiling your schemas can now also be inspected from the error list.
![](https://i.imgur.com/LJytm8L.png)