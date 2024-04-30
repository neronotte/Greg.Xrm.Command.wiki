List settings defined for the current environment

## Arguments

| Long Name  | Short Name | Required? | Description                                                                                                                                                     | Default value | Valid values  |
|------------|------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|---------------|
| `origin`   | `o`        | N         | Indicates if the list of settings to retrieve is the whole list of settings, or just the settings in the specified solution.                                    | `Solution`    | Solution, All |
| `filter`   | `f`        | N         | Indicates if the list of settings to retrieve should include all settings, or only visible settings.                                                            | `Visible`     | Visible, All  |
| `format`   | `fmt`      | N         | The format of the output. Default is Text. Use Json to get the output in JSON format.                                                                           | -             | Text, Json    |
| `output`   | `out`      | N         | If the format specified is Json, this is the name of the file where the output will be saved. If not specified, the output will be written only to the console. | -             | String        |
| `solution` | `s`        | N         | The solution to get the settings from. If not specified, the default solution is considered.                                                                    | -             | String        |
