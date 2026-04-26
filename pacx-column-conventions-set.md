Allows to customize default naming conventions used when creating columns.

## Aliases

```Console
pacx column conventions update
pacx column set-conventions
pacx column setConventions
```

## Arguments

| Long Name                       | Short Name | Required? | Description                                                  | Default value | Valid values                          |
|---------------------------------|------------|-----------|--------------------------------------------------------------|---------------|---------------------------------------|
| `casing`                        | `c`        | N         | Casing style to be used for tables and columns schema names. | -             | Lower, Upper, Camel, Pascal, Preserve |
| `multiselect-option-set-suffix` | `msoss`    | N         | Suffix to be used for multi select option set columns.       | -             | String                                |
| `simple-option-set-suffix`      | `soss`     | N         | Suffix to be used for simple option set columns.             | -             | String                                |
