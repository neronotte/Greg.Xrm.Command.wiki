Lists all solutions in the current environment.

## Arguments

| Long Name | Short Name | Required? | Description                                                                             | Default value  | Valid values                      |
|-----------|------------|-----------|-----------------------------------------------------------------------------------------|----------------|-----------------------------------|
| `type`    | `t`        | N         | Type of solutions to list (Managed, Unmanaged, Both).                                   | `Both`         | Managed, Unmanaged, Both          |
| `hidden`  | `hid`      | N         | Shows all solutions, including the ones that are not visible via make.powerapps.com UI. | -              | true, false                       |
| `format`  | `f`        | N         | Chooses how to generate the output.                                                     | `TableCompact` | Table, TableCompact, Json         |
| `orderby` | `o`        | N         | Order of the output.                                                                    | `Name`         | Name, CreatedOn, ModifiedOn, Type |
