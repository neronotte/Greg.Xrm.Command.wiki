Updates an existing value on an option set (global or local).

## Arguments

| Long Name | Short Name | Required? | Description                                                                                                                     | Default value | Valid values |
|-----------|------------|-----------|---------------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `name`    | `n`        | N         | To be specified only if you want to update a global option set. It's the schema name of the global option set.                  | -             | String       |
| `table`   | `t`        | N         | To be specified only if you want to update a local option set. It's the schema name of the table that contains the option set.  | -             | String       |
| `column`  | `c`        | N         | To be specified only if you want to update a local option set. It's the schema name of the column that contains the option set. | -             | String       |
| `value`   | `v`        | Y         | The value of the option to update.                                                                                              | -             | Int32        |
| `label`   | `l`        | N         | The new label to set on the option.                                                                                             | -             | String       |
| `color`   | `col`      | N         | The exadecimal color code (e.g. #FF5733) of the new color to set on the option. The leading # is not mandatory.                 | -             | String       |
