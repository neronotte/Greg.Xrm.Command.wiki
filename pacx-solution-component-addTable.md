Adds a table (entity) to an unmanaged solution.

## Aliases

```Console
pacx solution component add-table
pacx solution component addEntity
pacx solution component add-entity
```

## Usage

This command can be used to add a table to an unmanaged solution by name. For example:

```
pacx solution component addTable -t account --solution <solution-name>
```

Add only the table shell without metadata:

```
pacx solution component addTable -t account --solution <solution-name> --shell
```

## Arguments

| Long Name               | Short Name | Required? | Description                                                                                                                                                                                  | Default value | Valid values |
|-------------------------|------------|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `table`                 | `t`        | Y         | The schema name (or display name) of the table to add to the solution.                                                                                                                       | -             | String       |
| `solution`              | `s`        | N         | The unique name of the solution. If not provided, the default solution will be used.                                                                                                         | -             | String       |
| `addRequiredComponents` | `r`        | N         | To be specified only if `componentType` is `Entity`. Indicates whether other solution components that are required by the solution component should also be added to the unmanaged solution. | `False`       | true, false  |
| `includeSubcomponents`  | `is`       | N         | To be specified only if `componentType` is `Entity`. Indicates whether the subcomponents should be included.                                                                                 | `False`       | true, false  |
| `shell`                 |            | N         | Add only the table shell, without metadata, subcomponents, or required components.                                                                                                           | `False`       | true, false  |
