Sets localized names and descriptions for an existing system view.

## Aliases

```Console
pacx views translate
```

## Usage

Set localized labels on a system view:

```Powershell
pacx view translate --name "Active Accounts" --table account --labels '1033:"Active Accounts", 1040:"Aziende attive"'
```

## Arguments

| Long Name     | Short Name | Required? | Description                                                                                   | Default value | Valid values |
|---------------|------------|-----------|-----------------------------------------------------------------------------------------------|---------------|--------------|
| `name`        | `n`        | Y         | The current name of the system view.                                                          | -             | String       |
| `table`       | `t`        | N         | The logical name of the table containing the view. Required when the view name is not unique. | -             | String       |
| `labels`      | `l`        | N         | Localized view names in the format LCID:"label".                                              | -             | String       |
| `description` | `d`        | N         | Localized view descriptions in the format LCID:"label".                                       | -             | String       |
| `no-publish`  | `np`       | N         | Skips publishing the metadata changes.                                                        | `False`       | true, false  |
