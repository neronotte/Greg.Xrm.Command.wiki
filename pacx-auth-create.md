Create and store authentication profiles on this computer. Can be also used to update an existing authentication profile.

## Arguments

| Long Name | Short Name | Required? | Description                                                                                                                                                                                                                                              | Default value | Valid values |
|-----------|------------|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `name`    | `n`        | Y         | The name you want to give to this authentication profile (maximum 30 characters).                                                                                                                                                                        | -             | String       |
| `conn`    | `cs`       | Y         | The [connection string](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/xrm-tooling/use-connection-strings-xrm-tooling-connect) that will be used to connect to the dataverse. If not provided, the login prompt will be displayed. | -             | String       |
