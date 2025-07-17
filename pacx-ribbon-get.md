Returns the full definition of a specific (application or table) ribbon (command bar).

## Arguments

| Long Name | Short Name | Required? | Description                                                                                                                                                                          | Default value | Valid values |
|-----------|------------|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `table`   | `t`        | N         | The logical name of the table to get the ribbon for. If not specified, application ribbons are returned                                                                              | -             | String       |
| `output`  | `o`        | N         | When specified, saves the ribbon definition in a local file. Should contain the name (absolute or relative to the current path) of the file that will contain the ribbon definition. | -             | String       |
| `autorun` | `r`        | N         | When specified, automatically opens the file containing the ribbon definition after export.                                                                                          | `False`       | true, false  |
