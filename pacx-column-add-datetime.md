Creates a datetime column.

## Aliases

```Console
pacx column add date
pacx column add time
```

## Usage

```Powershell
# Creates a simple date and time column
pacx column create --type DateTime -t tableName -n columnName

# Create date-only column
pacx column create --type DateTime -t tableName -n columnName --dateTimeBehavior DateOnly --dateTimeFormat DateOnly
pacx column create --type DateTime -t tableName -n columnName -dtb DateOnly -dtf DateOnly

# Create time-zone independent datetime
pacx column create --type DateTime -t tableName -n columnName --dateTimeBehavior TimeZoneIndependent

# Create user local datetime with date and time format
pacx column create --type DateTime -t tableName -n columnName --dateTimeBehavior UserLocal --dateTimeFormat DateAndTime
```

## Arguments

| Long Name       | Short Name | Required? | Description                                                                           | Default value | Valid values                                           |
|-----------------|------------|-----------|---------------------------------------------------------------------------------------|---------------|--------------------------------------------------------|
| `table`         | `t`        | Y         | The name of the entity for which you want to create an attribute                      | -             | String                                                 |
| `name`          | `n`        | Y         | The display name of the attribute.                                                    | -             | String                                                 |
| `schemaName`    | `sn`       | N         | The schema name of the attribute. If not specified, is deducted from the display name | -             | String                                                 |
| `description`   | `d`        | N         | The description of the attribute.                                                     | -             | String                                                 |
| `requiredLevel` | `r`        | N         | The required level of the attribute.                                                  | -             | None, SystemRequired, ApplicationRequired, Recommended |
| `dateTimeBehavior`      | `dtb`      | N         | For DateTime type columns indicates the DateTimeBehavior of the column.               | `UserLocal`   | UserLocal, TimeZoneIndependent, DateOnly               |
| `format`        | `dtf`      | N         | For DateTime type columns indicates the DateTimeFormat of the column.                 | `DateAndTime` | DateOnly, DateAndTime                                  |
| `imeMode`       | `ime`      | N         | Indicates the input method editor (IME) mode for the column.                          | `Disabled`    | Auto, Inactive, Active, Disabled                       |
| `audit`         | `a`        | N         | Indicates whether the attribute is enabled for auditing (default: true).              | -             | true, false                                            |
| `solution`      | `s`        | N         | The name of the unmanaged solution to which you want to add this attribute.           | -             | String                                                 |
