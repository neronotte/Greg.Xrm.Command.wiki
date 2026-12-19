Manages how you work with Dataverse solutions

## Command Groups

| Command Group                                              | Description                                                           |
|------------------------------------------------------------|-----------------------------------------------------------------------|
| [**pacx solution component**](pacx-solution-component)     | Actions applicable to Dataverse solution components                   |
| [**pacx solution translation**](pacx-solution-translation) | Commands to export and import Dataverse solution translation packages |

## Commands

| Command                                                                                  | Description                                                                                                         |
|------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| [**pacx solution create**](pacx-solution-create)                                         | Creates a new unmanaged solution in the current Dataverse environment, also creating the publisher, if needed.      |
| [**pacx solution delete**](pacx-solution-delete)                                         | Deletes a solution from the current Dataverse environment                                                           |
| [**pacx solution generateLateBoundConstants**](pacx-solution-generateLateBoundConstants) | Generates C# and/or JavaScript constants files from Dataverse metadata for a solution.                              |
| [**pacx solution getDefault**](pacx-solution-getDefault)                                 | Gets the default solution for the current environment, if it has been set via `solution setDefault`                 |
| [**pacx solution getPublisherList**](pacx-solution-getPublisherList)                     | Lists the available publishers in current Dataverse environment. It displays unique name, friendly name and prefix. |
| [**pacx solution history**](pacx-solution-history)                                       | Lists solution history events, including imports, exports and uninstalls, newest first.                             |
| [**pacx solution list**](pacx-solution-list)                                             | Lists all solutions in the current environment.                                                                     |
| [**pacx solution progress**](pacx-solution-progress)                                     | Shows the progress of a solution import selected by recency and optional solution unique name.                      |
| [**pacx solution setDefault**](pacx-solution-setDefault)                                 | Sets the default solution for the current environment                                                               |

