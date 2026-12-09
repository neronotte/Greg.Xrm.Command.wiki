Sets the environment-specific current value without adding it to a solution.

## Usage

Set the environment-specific current value:

```Powershell
pacx envvar value set --schemaName new_ServiceUrl --value "https://api.example.com"
```

## Arguments

| Long Name    | Short Name | Required? | Description                              | Default value | Valid values |
|--------------|------------|-----------|------------------------------------------|---------------|--------------|
| `schemaName` | `sn`       | Y         | Schema name of the environment variable. | -             | String       |
| `value`      | `v`        | Y         | Current value to set.                    | -             | String       |
