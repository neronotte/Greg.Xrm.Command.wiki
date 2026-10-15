Exports a Dataverse translation package for a solution and optionally unpacks it.

## Arguments

| Long Name  | Short Name | Required? | Description                                                                                                          | Default value | Valid values |
|------------|------------|-----------|----------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `solution` | `s`        | N         | The unique name of the solution whose translations should be exported. Uses the current default solution if omitted. | -             | String       |
| `path`     | `p`        | N         | The path of the .zip file to create. Defaults to the current folder.                                                 | -             | String       |
| `unpack`   | `u`        | N         | Unpacks the exported zip file into a folder next to the archive.                                                     | `False`       | true, false  |
