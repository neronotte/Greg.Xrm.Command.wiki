Deletes an environment variable definition and its current value.

## Usage

Delete a definition and its current value by schema name:

```Powershell
pacx envvar delete --schemaName new_ServiceUrl
```

## Arguments

| Long Name    | Short Name | Required? | Description                                        | Default value | Valid values |
|--------------|------------|-----------|----------------------------------------------------|---------------|--------------|
| `schemaName` | `sn`       | Y         | Schema name of the environment variable to delete. | -             | String       |
