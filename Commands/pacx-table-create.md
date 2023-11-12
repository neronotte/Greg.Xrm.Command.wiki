# pacx table create

Creates a new table in the dataverse environment that has previously been selected via `pacx auth select`

## Arguments

| Long Name                        | Short Name | Required? | Description                                              | Default value | Valid values                                                                             |
|----------------------------------|------------|-----------|----------------------------------------------------------|---------------|------------------------------------------------------------------------------------------|
| name                             | n          | Yes       |                                                          | -             | String                                                                                   |
| plural                           | p          |           |                                                          | -             | String                                                                                   |
| schemaName                       | sn         |           |                                                          | -             | String                                                                                   |
| description                      | d          |           |                                                          | -             | String                                                                                   |
| ownership                        | o          |           |                                                          | UserOwned     | None, UserOwned, TeamOwned, BusinessOwned, OrganizationOwned, BusinessParented, Filtered |
| isActivity                       | act        |           |                                                          | False         | true, false                                                                              |
| audit                            | a          |           |                                                          | True          | true, false                                                                              |
| primaryAttributeName             | pan        |           |                                                          | -             | String                                                                                   |
| primaryAttributeSchemaName       | pas        |           |                                                          | -             | String                                                                                   |
| primaryAttributeDescription      | pad        |           |                                                          | -             | String                                                                                   |
| primaryAttributeAutoNumberFormat | paan       |           |                                                          | -             | String                                                                                   |
| primaryAttributeRequiredLevel    | par        |           |                                                          | -             | Nullable`1                                                                               |
| primaryAttributeMaxLength        | palen      |           |                                                          | -             | Nullable`1                                                                               |
| solution                         | s          |           | The name of the solution where the table will be created | -             | String                                                                                   |
