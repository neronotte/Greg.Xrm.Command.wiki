## Introduction

In our [previous article](How-to-‐-Create-your-first-Tool) we created our first Tool for PACX. Now it's time to test and debug it.

## Create a new launch profile

Starting from `v1.2024.1.115` PACX is able to detect and run external tools. To test and debug your own tool you need to instruct PACX to load it, and VS to attach the debugger to the running process. You can do it creating a new Launch Profile in Visual Studio.

1) On the Visual Studio **Run selector** command bar button, click on **\<tool name\> Debug Properties**

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/9bd25638-7fcd-4e33-8f26-4987c5975274)

2) Click on **Create new run profile**, then **Executable**

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/902494ee-949b-4dc9-9081-4dab7e26799b)

3) On the newly created profile properties, you need to setup the path to the PACX executable. If you installed PACX via `dotnet tool`, the tool is available in the PATH environment variable, thus you can just type `pacx` there. Otherwise, you need to select the full path of `pacx.exe` executable on your local machine.

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/8e308b69-92b5-455f-add1-54ea1d37b0c7)

4) Using the command line arguments, you must indicate to pacx to load your own tool, and execute the command you want to debug. You can do it specifying the following option `--tool <full path of the compiled tool executable>`.

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/6fb34fb5-7384-498b-a223-0b77b45bb54d)

5) You can now close the current window.
6) To run your tool, on the run selector peek the newly created profile

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/a76a2409-716e-4f72-83bc-6a1516cef5db)

7) ...an click Run (or press F5).

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/46bf885d-dbf4-4157-b8f9-67b7ae71689f)

> PACX will terminate when the command ends, thus remember to put a breakpoint in your code to stop the debugger, otherwise the pacx window will disappear making harder to check what's going on.

### 🤔 My tool has an external package dependency, and on start it gives me the error "cannot load XXX". What should I do?

It may happen because by default assembly dependencies in .Net Core projects are not copied automatically in the `bin/debug` or `bin/relase` folder. To make it work you can follow the [Microsoft guidelines described here](https://learn.microsoft.com/en-us/dotnet/core/tutorials/creating-app-with-plugin-support#simple-plugin-with-no-dependencies):

1. Open your _MyFirstPacxTool.csproj_ in edit mode. It should be similar to the following

```XML
<Project Sdk="Microsoft.NET.Sdk">

	<PropertyGroup>
		<TargetFramework>net8.0</TargetFramework>
		<ImplicitUsings>enable</ImplicitUsings>
		<Nullable>enable</Nullable>
		<RootNamespace>MyFirstPacxTool</RootNamespace>
		<GeneratePackageOnBuild>True</GeneratePackageOnBuild>
	</PropertyGroup>


	<ItemGroup>
		<PackageReference Include="Greg.Xrm.Command.Interfaces" Version="1.1.1" />
		<PackageReference Include="EXTERNAL LIBRARY" Version="VERSION" />
	</ItemGroup>

</Project>
```

2. At the end of the `PropertyGroup` containing the `RootNamespace` node, add 

```XML
<EnableDynamicLoading>true</EnableDynamicLoading>
```

3. Moreover, locate the package reference to `Greg.Xrm.Command.Interfaces` and add the following subnode

```XML
<PackageReference Include="Greg.Xrm.Command.Interfaces" Version="1.1.1">
    <ExcludeAssets>runtime</ExcludeAssets>
</PackageReference>
```

4. Your final _MyFirstPacxTool.csproj_ file should look like this

```XML
<Project Sdk="Microsoft.NET.Sdk">

	<PropertyGroup>
		<TargetFramework>net8.0</TargetFramework>
		<ImplicitUsings>enable</ImplicitUsings>
		<Nullable>enable</Nullable>
		<RootNamespace>MyFirstPacxTool</RootNamespace>
		<GeneratePackageOnBuild>True</GeneratePackageOnBuild>
		<EnableDynamicLoading>true</EnableDynamicLoading>
	</PropertyGroup>


	<ItemGroup>
		<PackageReference Include="Greg.Xrm.Command.Interfaces" Version="1.1.1">
			<ExcludeAssets>runtime</ExcludeAssets>
		</PackageReference>
		<PackageReference Include="EXTERNAL LIBRARY" Version="VERSION" />
	</ItemGroup>

</Project>
```

5. Save the file.
6. Rebuild the project. If you access now your `bin\debug` or `bin\release` folder you'll see a lot more DLLs in there.
7. Hit F5, and enjoy debugging 😉

### What's next?

Now let's take a look on [how to deploy your tool locally](How-to-‐-Deploy-your-tool-locally) for day-by-day use.

## Index
[Back to the index](Tools-for-PACX)