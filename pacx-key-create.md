Creates an alternative key on a given table.

## Aliases

```Console
pacx key add
```

## Arguments

| Long Name    | Short Name | Required? | Description                                                                                                                                                                                               | Default value | Valid values |
|--------------|------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `table`      | `t`        | Y         | The logical name of the table where the key must be set.                                                                                                                                                  | -             | String       |
| `columns`    | `c`        | Y         | The logical names of the columns that should be part of the key, separated by commas.                                                                                                                     | -             | String       |
| `name`       | `n`        | N         | The display name of the key. If not provided, a name will be generated based on the table name.                                                                                                           | -             | String       |
| `schemaName` | `sn`       | N         | The schema name of the key. If not provided, a name will be generated based on the display name (Format: publisher prefix, underscore, display name all lowercase without spaces and special characters). | -             | String       |
| `solution`   | `s`        | N         | The name of the solution where the key will be created. If not provided, the default solution will be used.                                                                                               | -             | String       |
