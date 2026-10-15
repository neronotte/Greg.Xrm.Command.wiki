Imports a Dataverse translation package from a zip file or from a repacked folder.

## Arguments

| Long Name | Short Name | Required? | Description                                                                              | Default value | Valid values |
|-----------|------------|-----------|------------------------------------------------------------------------------------------|---------------|--------------|
| `path`    | `p`        | Y         | The path of the translation .zip file or the folder containing the translation payload.  | -             | String       |
| `repack`  | `r`        | N         | When a folder is specified, create a .zip from its content before importing it.          | `False`       | true, false  |
| `nowait`  | `nw`       | N         | Returns immediately after starting the import job instead of waiting for its completion. | `False`       | true, false  |
