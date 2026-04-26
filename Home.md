# Greg.Xrm.Command ⁓ aka PACX

PACX is a command line tool to interact with Dynamics 365 and Power Platform environments. It can be used to automate tasks that would otherwise require a lot of manual work. It can be also used to perform tasks that are not yet available in the official Dataverse/Power Platform user interface.

## 🛠️ Available commands

[Click here to access the full reference of all available PACX commands](Command-Directory).

## 🔐 Authentication Profile Management

PACX mimics the behavior of [Power Platform CLI](https://learn.microsoft.com/en-us/power-platform/developer/cli/introduction) commands, but tries to overcome it's pain point and limitations.

One of the key issues of PAC CLI is how it handles authentication to a given environment: you configure up an authentication profile once, then set it as default, and use it for any forthcoming command. That's quite easy, but troublesome if you, like me, work on many client projects and need to switch quickly between environments.

We solved this issue [providing 3 different strategies to manage authentication profiles](Authentication-Profile-Management).

## 🔃 Auto-update

PACX has an embedded auto-update mechanism. 

When you launch any command, PACX will check _in background_ for updates in the [official NuGet repo](https://www.nuget.org/packages/Greg.Xrm.Command).
If an update is found, when the current command ends **the tool is automatically updated with the newer version**.

If you want to **disable this auto-update**, you can use `pacx !config disableAutoUpdate` command.

If you want to **re-enable the auto-update**, you can use `pacx !config enableAutoUpdate`.


## 🧩 Extensibility

PACX is designed to be easily extended with new commands or features.
There are 2 different ways to extend the tool capabilities:

- 🌟 [Contributing to the Repo](https://github.com/neronotte/Greg.Xrm.Command/wiki/How-to-contribute)
- 📦 [Creating your own public or private Tools](https://github.com/neronotte/Greg.Xrm.Command/wiki/Tools-for-PACX): a tool is a set of PACX commands packaged in a single dll file that can be deployed locally for single use scenarios, or can be made available to the community via NuGet. Follow the instructions provided by the wiki page linked above to learn how to build, package and deploy your PACX Tools. **This is the preferred approach to add context specific commands**.

If you have created an interesting Plugin and you want to spread the word to the community, [🗣️ reach out to me](https://github.com/neronotte/Greg.Xrm.Command/discussions/new?category=show-and-tell) and I'll be glad to sponsor the tool in my pages!

## 🧪💬 Experimental: Chat with the wiki

**The feature below is experimental. Always double check the suggestions provided using the official help**.


<script src="https://context7.com/widget.js" data-library="/neronotte/greg.xrm.command"></script>

