# pacx column exportMetadata

Exports the metadata definition of a given column (for documentation purpose)

## Arguments

| Long Name | Short Name | Required? | Description                                                                                             | Default value | Valid values |
|-----------|------------|-----------|---------------------------------------------------------------------------------------------------------|---------------|--------------|
| table     | t          | Yes       | The name of the table containing the column to export                                                   | -             | String       |
| column    | c          | Yes       | The name of the column to export                                                                        | -             | String       |
| output    | o          |           | The name of the folder that will contain the file with the exported metadata. (default: current folder) | -             | String       |
| run       | r          |           | Automatically opens the file containing the exported metadata after export.                             | False         | true, false  |
