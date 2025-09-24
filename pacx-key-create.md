Creates an alternative key on a given table.

## Aliases

```Console
pacx key add
```

## Usage

You can use both forms: 

```Powershell

pacx key create --table account --columns accountnumber,telephone1
pacx key add --table account --columns accountnumber,telephone1
```

If you don't specify a **display name**, it will be inferred automatically using the following convention: `<table logical name> + '_key'`

If you don't specify a **schema name**, it will be inferred automatically using the following convention: `<publisher prefix> + '_' + <display name all lowercase without spaces and special characters>`
If the table schema name already starts with the publisher prefix, it won't be duplicated. E.g.:

```Powershell

pacx key create --table account ...        # -->  DisplayName: account_key, Schema Name: new_account_key
pacx key create --table new_something ...  # -->  DisplayName: new_something_key, Schema Name: new_something_key
```

You can specify the unique name of the solution where the key will be created. If not provided, the default solution will be used.

## Arguments

| Long Name    | Short Name | Required? | Description                                                                                                                                                                                               | Default value | Valid values |
|--------------|------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `table`      | `t`        | Y         | The logical name of the table where the key must be set.                                                                                                                                                  | -             | String       |
| `columns`    | `c`        | Y         | The logical names of the columns that should be part of the key, separated by commas.                                                                                                                     | -             | String       |
| `name`       | `n`        | N         | The display name of the key. If not provided, a name will be generated based on the table name.                                                                                                           | -             | String       |
| `schemaName` | `sn`       | N         | The schema name of the key. If not provided, a name will be generated based on the display name (Format: publisher prefix, underscore, display name all lowercase without spaces and special characters). | -             | String       |
| `solution`   | `s`        | N         | The name of the solution where the key will be created. If not provided, the default solution will be used.                                                                                               | -             | String       |
