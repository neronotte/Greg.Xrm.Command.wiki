Creates an optionset (picklist) column.

## Aliases

```Console
pacx column add picklist
pacx column add choice
pacx column add choices
```

## Usage

This type of column is used for storing a single choice from a predefined list of options. You can create a simple picklist with options, or use an existing global option set.
If you want to create a local option set column you can:

- Specify only the options labels, separated by commas, semicolons or pipes (|). The system will automatically generate the values for you.
- Specify the options as "label1:value1,label2:value2" to create a picklist with custom values.

As of now, you cannot specify a color for the picklist options.

Please note that if you specify the values, values must be specified for all options, and they must be unique. If you don't specify the values, the system will generate them automatically starting from the Publisher OptionSetPrefix + 0000.

If you want to create a multi-select picklist, you can use the `--multiselect` option. If you want to use an existing global option set, you can use the `--globalOptionSetName` option.

```Powershell
# Creates a simple picklist with options
pacx column create --type Picklist -t tableName -n columnName --options "Option 1,Option 2,Option 3"

# Create picklist with custom values
pacx column create --type Picklist -t tableName -n columnName --options "Red:100000000,Green:100000001,Blue:100000002"

# Create multi-select picklist
pacx column create --type Picklist -t tableName -n columnName --options "Tag1,Tag2,Tag3" --multiselect

# Use existing global option set
pacx column create --type Picklist -t tableName -n columnName --globalOptionSetName existing_global_optionset
```

You can also specify a default value for the picklist using the `--defaultValue` option. You can provide either the label or the value of the option (labels are matched first).

```Powershell
# Create picklist with default value by label
pacx column create --type Picklist -t tableName -n columnName --options "Red:100000000,Green:100000001,Blue:100000002" --defaultValue Green
# Create picklist with default value by value
pacx column create --type Picklist -t tableName -n columnName --options "Red,Green,Blue" --defaultValue 100000001 # Green
pacx column create --type Picklist -t tableName -n columnName --options "Red:100000000,Green:100000001,Blue:100000002" --defaultValue 100000001

```

## Arguments

| Long Name             | Short Name | Required? | Description                                                                                                                                                                                                                                       | Default value | Valid values                                           |
|-----------------------|------------|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------------------------------------------------|
| `table`               | `t`        | Y         | The name of the entity for which you want to create an attribute                                                                                                                                                                                  | -             | String                                                 |
| `name`                | `n`        | Y         | The display name of the attribute.                                                                                                                                                                                                                | -             | String                                                 |
| `schemaName`          | `sn`       | N         | The schema name of the attribute. If not specified, is deducted from the display name                                                                                                                                                             | -             | String                                                 |
| `description`         | `d`        | N         | The description of the attribute.                                                                                                                                                                                                                 | -             | String                                                 |
| `requiredLevel`       | `r`        | N         | The required level of the attribute.                                                                                                                                                                                                              | -             | None, SystemRequired, ApplicationRequired, Recommended |
| `globalOptionSetName` | `gon`      | N         | For Picklist type columns that must be tied to a global option set, provides the name of the global option set.                                                                                                                                   | -             | String                                                 |
| `options`             | `o`        | N         | The list of options for the attribute, as a single string separated by comma (,) or semicolon (;) or pipe. You can pass also values separating using syntax "label1:value1,label2:value2" If not provided, values will be automatically generated | -             | String                                                 |
| `defaultValue`        | `dv`       | N         | For Picklist type columns indicates the default value for the column. You can provide the name or the value. If not provided, is automatically evaluated by the system.                                                                           | -             | String                                                 |
| `multiselect`         | `m`        | N         | Indicates whether the attribute is a multi-select picklist (default: false).                                                                                                                                                                      | `False`       | true, false                                            |
| `audit`               | `a`        | N         | Indicates whether the attribute is enabled for auditing (default: true).                                                                                                                                                                          | -             | true, false                                            |
| `solution`            | `s`        | N         | The name of the unmanaged solution to which you want to add this attribute.                                                                                                                                                                       | -             | String                                                 |
