Creates a new table in the dataverse environment that has previously been selected via `pacx auth select`

## Aliases

```Console
pacx create table
```
## Usage

This command can be used to create a new table specifying a minimun set of information. You can simply type

```Command
pacx table create --name "My Table"
```

to create a new table named "My Table" in the solution set as default via `pacx solution setDefault`.
The table schema name will be generated automatically extrapolating only chars, numbers and underscores from the display name,setting them lowercase, prefixed with the solution's publisher prefix.
In this case, if the publisher prefix is `greg`), the generated schema name will be `greg_mytable`

## Arguments

| Long Name                          | Short Name | Required? | Description                                              | Default value | Valid values                                                                             |
|------------------------------------|------------|-----------|----------------------------------------------------------|---------------|------------------------------------------------------------------------------------------|
| `name`                             | `n`        | Y         |                                                          | -             | String                                                                                   |
| `plural`                           | `p`        | N         |                                                          | -             | String                                                                                   |
| `schemaName`                       | `sn`       | N         |                                                          | -             | String                                                                                   |
| `description`                      | `d`        | N         |                                                          | -             | String                                                                                   |
| `ownership`                        | `o`        | N         |                                                          | `UserOwned`   | None, UserOwned, TeamOwned, BusinessOwned, OrganizationOwned, BusinessParented, Filtered |
| `isActivity`                       | `act`      | N         |                                                          | `False`       | true, false                                                                              |
| `offline`                          | `off`      | N         |                                                          | `False`       | true, false                                                                              |
| `queue`                            | `queue`    | N         |                                                          | `False`       | true, false                                                                              |
| `feedback`                         | `fb`       | N         |                                                          | `False`       | true, false                                                                              |
| `notes`                            |            | N         |                                                          | `False`       | true, false                                                                              |
| `audit`                            | `a`        | N         |                                                          | `True`        | true, false                                                                              |
| `connection`                       | `conn`     | N         |                                                          | `True`        | true, false                                                                              |
| `primaryAttributeName`             | `pan`      | N         |                                                          | -             | String                                                                                   |
| `primaryAttributeSchemaName`       | `pas`      | N         |                                                          | -             | String                                                                                   |
| `primaryAttributeDescription`      | `pad`      | N         |                                                          | -             | String                                                                                   |
| `primaryAttributeAutoNumberFormat` | `paan`     | N         |                                                          | -             | String                                                                                   |
| `primaryAttributeRequiredLevel`    | `par`      | N         |                                                          | -             | None, SystemRequired, ApplicationRequired, Recommended                                   |
| `primaryAttributeMaxLength`        | `palen`    | N         |                                                          | -             | Int32                                                                                    |
| `solution`                         | `s`        | N         | The name of the solution where the table will be created | -             | String                                                                                   |
