Deletes a Dataverse Custom API and all its request parameters and response properties.

## Usage

Delete a Custom API with an interactive confirmation prompt:

```Powershell
pacx customapi delete -n nn_GregSum
```

Delete without confirmation (useful in scripts and CI pipelines):

```Powershell
pacx customapi delete -n nn_GregSum --force
```

This command also removes all associated request parameters and response properties. Use `pacx customapi list` first to verify the target.

## Arguments

| Long Name     | Short Name | Required? | Description                                                      | Default value | Valid values |
|---------------|------------|-----------|------------------------------------------------------------------|---------------|--------------|
| `unique-name` | `n`        | Y         | Unique name of the Custom API to delete (e.g. nn_GregSum).       | -             | String       |
| `force`       |            | N         | Skip the interactive confirmation prompt and delete immediately. | `False`       | true, false  |
