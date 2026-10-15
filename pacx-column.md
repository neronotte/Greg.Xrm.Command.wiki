Execute manipulations on Dataverse columns

## Command Groups

| Command Group                                          | Description                                                         |
|--------------------------------------------------------|---------------------------------------------------------------------|
| [**pacx column add**](pacx-column-add)                 | Specialized commands to create table columns of a given type        |
| [**pacx column conventions**](pacx-column-conventions) | Customize default conventions used while creating Dataverse columns |

## Commands

| Command                                                        | Description                                                                                                                                                                                                |
|----------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [**pacx column create**](pacx-column-create)                   | (DEPRECATED. Use specialized `column add <type>` commands instead) Creates a new column on a given Dataverse table                                                                                         |
| [**pacx column delete**](pacx-column-delete)                   | Deletes a column from a given Dataverse table.                                                                                                                                                             |
| [**pacx column exportMetadata**](pacx-column-exportMetadata)   | Exports the metadata definition of a given column (for documentation purpose)                                                                                                                              |
| [**pacx column getDependencies**](pacx-column-getDependencies) | Retrieves the list of solution components that depend from a given column                                                                                                                                  |
| [**pacx column seed**](pacx-column-seed)                       | Sets the seed for a given column. Is a proxy for [SetAutoNumberSeed Action](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/reference/setautonumberseed?view=dataverse-latest) |
| [**pacx column translate**](pacx-column-translate)             | Sets localized display names for an existing column.                                                                                                                                                       |

