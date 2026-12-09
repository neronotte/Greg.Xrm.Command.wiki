Removes the current value so Dataverse falls back to the default value.

## Usage

Remove the current value and fall back to the default value:

```Powershell
pacx envvar value clear --schemaName new_ServiceUrl
```

## Arguments

| Long Name    | Short Name | Required? | Description                              | Default value | Valid values |
|--------------|------------|-----------|------------------------------------------|---------------|--------------|
| `schemaName` | `sn`       | Y         | Schema name of the environment variable. | -             | String       |
