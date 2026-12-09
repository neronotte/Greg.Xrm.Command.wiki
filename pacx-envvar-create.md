Creates an environment variable definition and adds it to an unmanaged solution.

## Usage

Create a string environment variable with a default value and add its definition to a solution:

```Powershell
pacx envvar create --schemaName new_ServiceUrl --displayName ServiceUrl --type String --defaultValue "https://api.example.com" --solution MySolution
```

## Arguments

| Long Name      | Short Name | Required? | Description                                                               | Default value | Valid values                  |
|----------------|------------|-----------|---------------------------------------------------------------------------|---------------|-------------------------------|
| `schemaName`   | `sn`       | Y         | Unique schema name, including the publisher prefix.                       | -             | String                        |
| `displayName`  | `dn`       | Y         | Display name for the environment variable.                                | -             | String                        |
| `type`         | `t`        | Y         | Type: String, Number, Boolean, or Json.                                   | -             | String, Number, Boolean, Json |
| `description`  | `d`        | N         | Optional description.                                                     | -             | String                        |
| `defaultValue` | `dv`       | N         | Optional default value (maximum 2000 characters).                         | -             | String                        |
| `isRequired`   | `r`        | N         | Marks the variable as required.                                           | `False`       | true, false                   |
| `solution`     | `s`        | N         | Unmanaged solution name. Uses the configured default solution if omitted. | -             | String                        |
