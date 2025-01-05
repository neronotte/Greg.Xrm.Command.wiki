You [created](How-to-‐-Create-your-first-Plugin), [tested](How-to-‐-Debug-your-first-plugin) and [deployed locally](How-to-‐-Deploy-your-plugin-locally) your plugin, now it's time to make it available to the community!

Plugins can be deployed as [NuGet Packages](https://www.nuget.org/).

_**!!! WARNING !!!**_

**Third party plugins can be harmful**. PACX authors don't manage or have any responsibility on PACX plugin codebases that are not explicitly listed in this documentation. Be sure to download and install only plugins whose source/author is trusted. PACX creators deny any liability that my be associated with an improper use of PACX plugins.

Now let's start creating our plugin package!

## Configure your project to output a NuGet package

If you created your project following the steps described in the previous articles of this series, your plugin project is already ready to generate a NuGet project. 

1) In Visual Studio, **Solution Explorer**, right click on your project, then **Properties**.

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/ada55f1e-781c-4453-a899-bc261722e701)

2) In the panel that will show up, flag "Produce a package file during build operations"

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/7eaaf9e5-f8f4-4943-9b48-6feed790b82e)

3) Now it's time to fill in the info of your Plugin Package. We list below the main ones (the required ones), you can find info for the other package properties in the official NuGet documetation
   - **Package ID**: leave it as it is, it must match your plugin assembly name
   - **Title**: add a meaningful title for your package
   - **Version**: this is the version that will be listed in NuGet and used during the installation
   - **README**: this should point to a README.md file we suggest to put in the root folder of your plugin assembly. The readme should contain information about the commands provided by your plugin
   - **Pack as .NET tool**: DO NOT FLAG this.

4) Rebuild your plugin assembly. You will find a `.nupkg` file in the `\bin\Debug` folder.

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/d919789d-8a75-44de-964f-040f081fa375)

## Upload your package on NuGet

Once you have your NuGet package ready, [you can follow official MS walkthrough](https://learn.microsoft.com/en-us/nuget/nuget-org/publish-a-package) to upload the package on NuGet. Once the package is listed, NuGet will show a page like this:

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/898ade42-95d3-4245-83c8-66501fa85a77)

And the package is ready to be installed via

```Powershell

pacx plugin install --name MyFirstPacxPlugin

```

No more excuses... start creating plugins! 🚀

## Index
[Back to the index](Plugins-for-PACX)