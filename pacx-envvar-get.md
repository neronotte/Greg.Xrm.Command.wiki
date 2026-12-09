Shows an environment variable definition, including its default and current values.

## Usage

Show a definition and its current value by schema name:

```Powershell
pacx envvar get --schemaName new_ServiceUrl
```

## Arguments

| Long Name    | Short Name | Required? | Description                              | Default value | Valid values |
|--------------|------------|-----------|------------------------------------------|---------------|--------------|
| `schemaName` | `sn`       | Y         | Schema name of the environment variable. | -             | String       |
