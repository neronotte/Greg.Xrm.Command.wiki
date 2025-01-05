## Introduction

In our previous articles we have seen [how to create your first plugin](How-to-‐-Create-your-first-Plugin), and [how to debug it](How-to-‐-Debug-your-first-plugin). Now that plugin is ready, you can deploy it locally to being able to run it via command line without visual studio.

## Plugin Storage Folder

PACX saves all its settings under `C:\Users\<username>\AppData\Local\Greg.Xrm.Command\` (root folder). On startup, if the `--plugin` argument is not specified, PACX searches for additional plugins under the `Plugins` subfolder.

Each plugin must have his own sub-folder. The name of the subfolder must match the name of the plugin DLL.

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/fda2c4cd-b3e0-4412-b33e-460b7e060d8c)

Within that subfolder you have to store the plugin dll and all its external dependencies (if needed).

## Step-by-step

1) Using Visual Studio, compile your plugin code.
2) Access the folder containing the outputs of the build process (in my example, `C:\Sources\Plugins\MyFirstPacxPlugin\MyFirstPacxPlugin\bin\Debug\net8.0`)
3) Copy that folder
4) Access `C:\Users\<username>\AppData\Local\Greg.Xrm.Command\Plugins` (create it if it's not there)
5) Paste the net8.0 folder you copied in step 3
6) Rename the folder you pasted equal to the name of the plugin dll (without extension). In our case `MyFirstPacxPlugin`

This is the expected output

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/a9986a66-7b38-44bb-97f2-2c256c468397)

If you open a console and run `pacx`, you'll see your plugin commands being automatically loaded and displayed in the help window.

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/f60a7032-b56c-440f-9fd7-e6b8388772af)

If the plugin you've build is worth of being shared with the community, [follow the last tutorial of the serie](How-to-‐-Make-your-plugin-available-to-the-community)!

## Index
[Back to the index](Plugins-for-PACX)