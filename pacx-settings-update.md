Updates metadata of a setting

## Aliases

```Console
pacx settings update
pacx update-setting
```

## Arguments

| Long Name      | Short Name | Required? | Description                                                                                                                                                                          | Default value | Valid values           |
|----------------|------------|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|------------------------|
| `name`         | `n`        | Y         | The unique name of the setting to update.                                                                                                                                            | -             | String                 |
| `description`  | `d`        | N         | If specified, updates the description of the setting.                                                                                                                                | -             | String                 |
| `defaultValue` | `dv`       | N         | If specified, updates the default value of the setting. It should match the setting type. For booleans you can also provide an int value: 0 means false, any other value means true. | -             | String                 |
| `change`       | `c`        | N         | If specified, updates the overriddable level of the setting.                                                                                                                         | -             | None, Env, App, EnvApp |
| `rel`          | `r`        | N         | If specified, updates the release level of the setting.                                                                                                                              | -             | GA, Preview            |
| `url`          | `u`        | N         | If specified, updates the information URL of the setting.                                                                                                                            | -             | String                 |
