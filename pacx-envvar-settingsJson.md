Generates a settings JSON object for one environment variable.

## Usage

Write the extended PAC settings object:

```Powershell
pacx envvar settingsJson --schemaName new_Configuration --format Pac
```

Write the deployment settings entry with a target environment value:

```Powershell
pacx envvar settingsJson --schemaName new_Configuration --format Deployment --value '{"Url":"https://example.com"}'
```

## Arguments

| Long Name    | Short Name | Required? | Description                                                                     | Default value | Valid values    |
|--------------|------------|-----------|---------------------------------------------------------------------------------|---------------|-----------------|
| `schemaName` | `sn`       | Y         | Schema name of the environment variable.                                        | -             | String          |
| `format`     | `f`        | N         | Output shape: Pac for extended metadata or Deployment for SchemaName and Value. | `Pac`         | Pac, Deployment |
| `value`      | `v`        | N         | Target environment value to include. Defaults to an empty string.               | -             | String          |
