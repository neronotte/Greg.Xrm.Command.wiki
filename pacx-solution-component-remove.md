Removes a solution component from an unmanaged solution.

## Usage

This command can be used to remove a component from an unmanaged solution. The `--componentId` parameter expects the **ObjectId** of the component (i.e., the id of the underlying object such as a table, field, or web resource), **not** the `solutioncomponentid`.

You can retrieve the ObjectId of the components in a solution by running:

```
pacx solution component list --solution <solution-name>
```

The value in the **Object ID** column is what should be passed as `--componentId`. For example:

```
pacx solution component remove --componentId <object-id> --solution <solution-name>
```

## Arguments

| Long Name     | Short Name | Required? | Description                                                                                                                                                                                                                            | Default value | Valid values |
|---------------|------------|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `componentId` | `id`       | Y         | The ObjectId of the solution component to remove. This is the 'Object ID' value shown by the 'solution component list' command, which corresponds to the objectid field of the solutioncomponent record (NOT the solutioncomponentid). | -             | Guid         |
| `solution`    | `s`        | N         | The unique name of the solution. If not provided, the default solution will be used.                                                                                                                                                   | -             | String       |
