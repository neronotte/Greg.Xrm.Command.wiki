Sets localized display names for an existing column.

## Usage

Set one or more localized labels on a column:

```Powershell
pacx column translate --table account --column new_name --labels '1033:"Customer name", 1040:"Nome cliente"'
```

## Arguments

| Long Name     | Short Name | Required? | Description                                                                               | Default value | Valid values |
|---------------|------------|-----------|-------------------------------------------------------------------------------------------|---------------|--------------|
| `table`       | `t`        | Y         | The logical name of the table containing the column.                                      | -             | String       |
| `column`      | `c`        | Y         | The logical name of the column to translate.                                              | -             | String       |
| `labels`      | `l`        | N         | Localized labels in the format LCID:"label", for example 1033:"Customer", 1040:"Cliente". | -             | String       |
| `description` | `d`        | N         | Localized descriptions in the format LCID:"label".                                        | -             | String       |
| `true-label`  | `tl`       | N         | Localized True labels for Boolean columns.                                                | -             | String       |
| `false-label` | `fl`       | N         | Localized False labels for Boolean columns.                                               | -             | String       |
| `no-publish`  | `np`       | N         | Skips publishing the metadata changes.                                                    | `False`       | true, false  |
