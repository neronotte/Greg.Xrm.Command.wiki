# Greg.Xrm.Command ⁓ aka PACX

PACX is a command line tool to interact with Dynamics 365 and Power Platform environments. It can be used to automate tasks that would otherwise require a lot of manual work. It can be also used to perform tasks that are not yet available in the official Dataverse/Power Platform user interface.

## 🛠️ Available commands

To date, [`PACX` provides _over 100 commands_](Command-Directory), designed to simplify and/or accelerate all operations that can be performed through the _Power Platform Maker Portal_ and for which there is a concrete benefit in executing them via command line.

The advantages of a CLI-based approach over traditional point-and-click interactions are manifold:

* ⚙️ **Automation & Repeatability** — repetitive operations can be scripted and scheduled via cron jobs or CI/CD pipelines, virtually eliminating human error in standardized workflows.
* ⚡ **Speed & Efficiency** — commands can be chained together to build complex workflows in just a few lines, with execution times significantly faster than manual UI navigation.
* 📦 **Batch Execution** — the same operation can be applied across dozens or hundreds of environments and resources simultaneously, at a scale that is simply impractical through a graphical interface.
* 🔍 **Traceability & Control** — every operation produces structured, auditable logs and can be versioned alongside application code in systems such as Git, naturally supporting a Configuration as Code approach.
* 🔗 **DevOps/ALM Integration** — PACX runs in headless environments (servers, containers, build agents) and integrates seamlessly into modern delivery pipelines such as Azure DevOps and GitHub Actions.
* 🤖 **AI-Readiness** — CLI tools are inherently well-suited for AI-driven automation: large language models and AI agents can invoke command-line interfaces programmatically with far greater ease than they can interact with graphical UIs, making PACX a natural integration point for AI-powered workflows and copilot scenarios on top of Power Platform.

Commands are organized into semantic namespaces by "macro-topic", structured as a tree hierarchy.

[Click here to access the full reference of all available commands](Command-Directory).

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

