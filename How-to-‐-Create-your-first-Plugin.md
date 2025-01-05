## Introduction

A Plugin is basically a .NET DLL containing commands that PACX will discover, load and execute at runtime.

Creating a new plugin is quite straightforward, just follow the steps described below.

## Plugin project setup

1) Open Visual Studio (2022) and select **Create a new project**

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/b7410946-91c5-4fde-bac0-a2ed2d10de4c)

2) On the project template selector, choose **Class Library** project (the one for **.NET or .NET Standard**, not .NET Framework), then click **Next**

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/42242dd3-887a-4fb3-a0f6-03c691aefd3b)

3) Choose the name and the location where to store the plugin project, then click **Next**

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/e97cc4f9-af14-488a-969c-6fcc52b086de)

4) On the Framework selector window, select desired framework then click **Create**. Supported frameworks are **.NET 7.0** or **.NET 8.00** depending on the **pacx** version: pacx versions 1.2024.7.* or below are on .NET 7.0, while pacx versions 1.2024.9.* are on .NET 8.0 (`Greg.Xrm.Command.Interface` package, we'll see it later, should be on version 1.1.0 or upper) 

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/f9545d46-39ba-4cff-82d4-8f9743b47c36)

5) The plugin project will be created, as usual with the sample **Class1**

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/685f977e-c72b-4c21-944b-e02174f56e06)

6) Now you need to import `Greg.Xrm.Command.Interfaces` NuGet Package. This package contains all the base classes and interfaces that are required to create and setup your commands. Right click on **Dependencies**, then **Manage NuGet Packages...**

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/eed14e3d-177b-445a-a48d-b1c65a54ed40)

7) On the **Browse **window, search for `Greg.Xrm.Command.Interfaces`. At this moment you may need to check the _Include prerelease_ checkbox in order to display the NuGet package. Once found, click **Install**. You may need to click "ok" or "accept" in the upcoming confirmation windows.

![image](https://github.com/neronotte/Greg.Xrm.Command/assets/1436173/ea46f6a2-fbd2-41e2-8835-4537a7b3593b)

8) Now that the required dependency is installed you can start creating your commands!

## Create a new command

The steps required to create a new command are the same described in the [How to contribute](How-to-contribute) wiki, except that you are free to place the command class anywhere in your plugin project.

### The command class

A command is represented by a POCO class that describes your command arguments:

```C#
public class DoSomethingCommand
{
}
```

Command class name must end with `Command`, and must be decorated with the `[Command]` attribute to specify:

- The **verbs** the command must respond to
- The text to be provided when user asks for **help** on the command

In the following example, command can be invoked via `pacx do something`:

```C#
[Command("do", "something", HelpText="this command does something")]
public class DoSomethingCommand
{
}
```

Tipically, your command may have options. Options can be defined using c# properties, decorated with the `[Option]` attribute.

```C#
[Command("do", "something", HelpText="this command does something")]
public class DoSomethingCommand
{
    [Option("name", "n", HelpText = "The name of the thing to do")]
    public string Name { get; set; }
}
```

In the `Option` attribute you must specify:

| Argument | Req? | Description |
|---|---|---|
| `longName` | mandatory, implicit | the long name of the command option. This is the name that will be used via `--` prefix |
| `shortName` | mandatory, implicit | the short name of the command option. This is the name that will be used via `-` prefix. It should be no longer than 4 chars. |
| `HelpText` | optional, explicit | the text to be shown when the user asks for help on the command. Is the same text that is written in the command docs. |
| `DefaultValue`| optional, explicit | a static value to be used when the user doesn't provide any value for the current option. |
| `SuppressValuesHelp` | optional | useful only for enum type properties. Instructs the help generation infrastructure service to not to automatically expose all the supported values of the enum. Useful when not all the enum values are valid for your command. |

Required arguments must be decorated with the `Required` attribute found in `System.ComponentModel.DataAnnotations` namespace. 
The actual presence of the required arguments in the command line provided by the user is automatically checked by the commanding infrastructure. There's no actual need to check for required arguments manually in the command code.

```C#
[Command("do", "something", HelpText="this command does something")]
public class DoSomethingCommand
{
    [Option("name", "n", HelpText = "The name of the thing to do")]
    [Required]
    public string Name { get; set; }
}
```

> **PLEASE NOTE**: All validators from the `System.ComponentModel.DataAnnotations` namespace are supported and managed by the commanding infrastructure.
> For complex validations, the suggested approach is to use the Validation Attributes provided by the above namespace, and/or implement [IValidatableObject](https://learn.microsoft.com/it-it/dotnet/api/system.componentmodel.dataannotations.ivalidatableobject) in your command class.
> Avoid adding validation logic in you Command Executor class, unless you need to rely on external services for your validations (e.g. if you need to validate an info against Dataverse data).

### The command executor class

Once you created the command definition, is time to think about command business logic.
Command business logic must be wrapped in a class called **command executor**. A few guidelines:

- The command executor must be placed in the same folder of the command.
- The command executor class must match the name of the command class, + "executor" suffix (e.g. DoSomethingCommand --> DoSomethingCommandExecutor).
- The command executor must implement `ICommandExecutor<CommandType>` interface.

```C#
public class DoSomethingCommandExecutor : ICommandExecutor<DoSomethingCommand>
{
    public async Task<CommandResult> ExecuteAsync(DoSomethingCommand command, CancellationToken cancellationToken)
    {
        ...
    }
}
```

Command executors are activated via Dependency Injection pipelines, so any dependency required by your command should be injected via constructor parameters.
2 commond dependencies that are used by all commands are:

- `IOutput`: interface that must be used to write something in the output stream of the command. 
- `IOrganizationServiceRepository`: interface that must be used to access the connection to the CRM.

> **Important!**: Don't write directly using Console.Write(), always use IOutput to write to the output stream.

This means that, most of the time, your command executor should look like this:

```C#
public class DoSomethingCommandExecutor : ICommandExecutor<DoSomethingCommand>
{
    private readonly IOutput output;
    private readonly IOrganizationServiceRepository organizationServiceRepository;

    public DoSomethingCommandExecutor(
        IOutput output, 
        IOrganizationServiceRepository organizationServiceRepository)
    {
        this.output = output;
        this.organizationServiceRepository = organizationServiceRepository;
    }

    public async Task<CommandResult> ExecuteAsync(DoSomethingCommand command, CancellationToken cancellationToken)
    {
        this.output.Write($"Connecting to the current dataverse environment...");
        var crm = await this.organizationServiceRepository.GetCurrentConnectionAsync();
        this.output.WriteLine("Done", ConsoleColor.Green);

        /* ... your logic here ... */

        return CommandResult.Success();
    }
}
```
### Command result management

The `ExecuteAsync` method returns a `CommandResult` instance. That object can be used to return values from the command (e.g., `table create` command returns the **table ID** and the **primary attribute ID**), or to instruct the commanding infrastructure that something wrong happened.

If you want to return values for the command, you can use a dictionary-like approach:

```C#
var result = CommandResult.Success();
result["Table ID"] = response.EntityId;
result["Primary Column ID"] = response.AttributeId;
return result;
```

Otherwise, if you need to return an Exception, you can do the following:

```C#
try
{
   ...do something...
}
catch(Exceptio ex)
{
    return CommandResult.Fail(ex.Message, ex);
}
```

> **Please note**: The commanding infrastructure will print out automatically the command result values and/or the exceptions, you don't need to do any specific logic to printout those values in your command logic.

### Sample Command

Let's create a sample command that does nothing but writes an `Hello World!` on the output. 

```C#
using Greg.Xrm.Command;
using Greg.Xrm.Command.Services.Output;
using System.ComponentModel.DataAnnotations;

namespace MyFirstPacxPlugin
{
    [Command("hello")]
    public class HelloWorldCommand
    {
        [Option("name", "n", "The name of the person to greet")]
        [Required]
        public string Name { get; set; }
    }

    public class HelloWorldCommandExecutor : ICommandExecutor<HelloWorldCommand>
    {
        private readonly IOutput output;

        public HelloWorldCommandExecutor(IOutput output)
        {
            this.output = output;
        }

        public Task<CommandResult> ExecuteAsync(HelloWorldCommand command, CancellationToken cancellationToken)
        {
            this.output.WriteLine($"Hello {command.Name}!");
            return Task.FromResult(CommandResult.Success());
        }
    }
}

```

Now you are ready to [debug your first plugin](How-to-‐-Debug-your-first-plugin)!

## Index
[Back to the index](Plugins-for-PACX)