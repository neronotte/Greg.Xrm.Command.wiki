Deletes a column from a given Dataverse table.

## Aliases

```Console
pacx delete column
```

## Arguments

| Long Name    | Short Name | Required? | Description                                                                                               | Default value | Valid values |
|--------------|------------|-----------|-----------------------------------------------------------------------------------------------------------|---------------|--------------|
| `table`      | `t`        | Y         | The schema name of the table that contains the column to delete.                                          | -             | String       |
| `schemaName` | `sn`       | Y         | The schema name of the column to delete.                                                                  | -             | String       |
| `force`      | `f`        | N         | (preview) If specified, tries to force the deletion removing the column dependencies (thanks @daryllabar) | `False`       | true, false  |
