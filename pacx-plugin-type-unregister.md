Removes a plugin type registration. If the type has registered steps, the command will list them and stop unless --force is specified.

## Aliases

```Console
pacx plugin type remove
pacx plugin type del
```

## Usage

To remove a plugin type, you can identify it by its unique identifier or by name:

```Powershell
# By unique identifier
pacx plugin type unregister --id 3fa85f64-5717-4562-b3fc-2c963f66afa6
```


```Powershell
# By name (fuzzy match)
pacx plugin type unregister --name MyProject.Plugins.AccountPlugin
```


If the plugin type has registered steps the command will list them and stop. Use `--force` to delete the steps automatically before removing the type:

```Powershell
# Force removal including all registered steps
pacx plugin type unregister --name MyProject.Plugins.AccountPlugin --force
```

## Arguments

| Long Name | Short Name | Required? | Description                                                                                                                        | Default value | Valid values |
|-----------|------------|-----------|------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `id`      | `id`       | N         | The unique identifier of the plugin type to be removed.                                                                            | -             | Guid         |
| `name`    | `n`        | N         | Name (or partial name) of the plugin type to be removed. Resolved via fuzzy search.                                                | -             | String       |
| `force`   | `f`        | N         | When specified, all registered steps (and their images) belonging to this plugin type are deleted before removing the type itself. | `False`       | true, false  |
