Updates definition metadata and adds the definition to an unmanaged solution.

## Usage

Update a definition's default value and include it in a solution:

```Powershell
pacx envvar update --schemaName new_ServiceUrl --defaultValue "https://api.example.com" --solution MySolution
```

## Arguments

| Long Name      | Short Name | Required? | Description                                                               | Default value | Valid values |
|----------------|------------|-----------|---------------------------------------------------------------------------|---------------|--------------|
| `schemaName`   | `sn`       | Y         | Schema name of the environment variable.                                  | -             | String       |
| `displayName`  | `dn`       | N         | New display name.                                                         | -             | String       |
| `description`  | `d`        | N         | New description. Use an empty string to clear it.                         |               | String       |
| `defaultValue` | `dv`       | N         | New default value. Use an empty string to clear it.                       |               | String       |
| `solution`     | `s`        | N         | Unmanaged solution name. Uses the configured default solution if omitted. | -             | String       |
