(Preview) Creates a new Javascript webresource from a template

## Aliases

```Console
pacx wr js create
pacx wr create js
pacx webresources create js
```

## Arguments

| Long Name   | Short Name | Required? | Description                                                                                                                                                                       | Default value | Valid values        |
|-------------|------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|---------------------|
| `for`       | `f`        | N         | Indicates if the JS web resource to create is for a form, a ribbon command, or other                                                                                              | `Form`        | Form, Ribbon, Other |
| `table`     | `t`        | N         | Name of the table related to the JS. Mandatory for form JS. Optional for Ribbon JS (if not specified, is assumed as a global ribbon command). Must not be specified for Other JS. | -             | String              |
| `namespace` | `ns`       | N         | Namespace for the generated webresources. If not specified, the **uniquename** of the default solution publisher will be used.                                                    | -             | String              |
| `solution`  | `s`        | N         | The name of the solution that will contain the creted WebResource. Is used to deduct the namespace, if not explicitly set.                                                        | -             | String              |
