Sets localized singular and plural names for an existing table.

## Usage

Set localized singular and plural table names:

```Powershell
pacx table translate --table account --singular '1033:"Account", 1040:"Azienda"' --plural '1033:"Accounts", 1040:"Aziende"'
```

## Arguments

| Long Name     | Short Name | Required? | Description                                              | Default value | Valid values |
|---------------|------------|-----------|----------------------------------------------------------|---------------|--------------|
| `table`       | `t`        | Y         | The logical name of the table to translate.              | -             | String       |
| `singular`    | `s`        | Y         | Localized singular names in the format LCID:"label".     | -             | String       |
| `plural`      | `p`        | Y         | Localized plural names in the format LCID:"label".       | -             | String       |
| `description` | `d`        | N         | Localized table descriptions in the format LCID:"label". | -             | String       |
| `no-publish`  | `np`       | N         | Skips publishing the metadata changes.                   | `False`       | true, false  |
