Creates a boolean column.

## Aliases

```Console
pacx column add bool
pacx column add yesno
```

## Usage

```Powershell
# Creates a simple true/false column
pacx column create --type Boolean -t tableName -n columnName

# Change the labels for True and False values
pacx column create --type Boolean -t tableName -n columnName --trueLabel Yes --falseLabel No
```

## Arguments

| Long Name       | Short Name | Required? | Description                                                                                | Default value | Valid values                                           |
|-----------------|------------|-----------|--------------------------------------------------------------------------------------------|---------------|--------------------------------------------------------|
| `table`         | `t`        | Y         | The name of the entity for which you want to create an attribute                           | -             | String                                                 |
| `name`          | `n`        | Y         | The display name of the attribute.                                                         | -             | String                                                 |
| `schemaName`    | `sn`       | N         | The schema name of the attribute. If not specified, is deducted from the display name      | -             | String                                                 |
| `description`   | `d`        | N         | The description of the attribute.                                                          | -             | String                                                 |
| `requiredLevel` | `r`        | N         | The required level of the attribute.                                                       | -             | None, SystemRequired, ApplicationRequired, Recommended |
| `trueLabel`     | `tl`       | N         | For Boolean type columns that represents the Label to be associated to the "True" value.   | `True`        | String                                                 |
| `falseLabel`    | `fl`       | N         | For  Boolean type columns that represents the Label to be associated to the "False" value. | `False`       | String                                                 |
| `audit`         | `a`        | N         | Indicates whether the attribute is enabled for auditing (default: true).                   | -             | true, false                                            |
| `solution`      | `s`        | N         | The name of the unmanaged solution to which you want to add this attribute.                | -             | String                                                 |
