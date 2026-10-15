Sets localized metadata and value labels for an existing option set.

## Usage

Set localized labels on an option set value:

```Powershell
pacx optionset translate --name new_status --value 100000000 --labels '1033:"Pending", 1040:"In attesa"'
```

Set the localized display name and description of a global option set:

```Powershell
pacx optionset translate --name new_status --displayName '1033:"Contract status", 1040:"Stato contratto"' --description '1033:"Available statuses", 1040:"Stati disponibili"'
```

## Arguments

| Long Name     | Short Name | Required? | Description                                              | Default value | Valid values |
|---------------|------------|-----------|----------------------------------------------------------|---------------|--------------|
| `name`        | `n`        | N         | The schema name of a global option set.                  | -             | String       |
| `table`       | `t`        | N         | The logical name of the table containing a local choice. | -             | String       |
| `column`      | `c`        | N         | The logical name of the local choice column.             | -             | String       |
| `value`       | `v`        | N         | The numeric value of the option.                         | -             | Int32        |
| `labels`      | `l`        | N         | Localized labels in the format LCID:"label".             | -             | String       |
| `displayName` | `dn`       | N         | Localized display names for a global option set.         | -             | String       |
| `description` | `d`        | N         | Localized descriptions for a global option set.          | -             | String       |
| `no-publish`  | `np`       | N         | Skips publishing the metadata changes.                   | `False`       | true, false  |
