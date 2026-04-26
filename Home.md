# Greg.Xrm.Command ⁓ aka PACX

PACX is a command line tool to interact with Dynamics 365 and Power Platform environments. It can be used to automate tasks that would otherwise require a lot of manual work. It can be also used to perform tasks that are not yet available in the official Dataverse/Power Platform user interface.

## 🛠️ Available commands

[Click here to access the full reference of all available PACX commands](Command-Directory).

## 🔐 Authentication Profile Management

PACX mimics the behavior of [Power Platform CLI](https://learn.microsoft.com/en-us/power-platform/developer/cli/introduction) commands, but tries to overcome it's pain point and limitations.

One of the key issues of PAC CLI is how it handles authentication towards an environment: you set up an authentication profile once, then set it as default, and use it for any forthcoming command. That's quite easy, but troublesome if you, like me, work on many client projects and need to switch quickly between environments.

We solved this issue [providing different **authentication profile management** strategies](Authentication-Profile-Management).