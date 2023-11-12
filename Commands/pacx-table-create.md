Creates a new table in the dataverse environment that has previously been selected via `pacx auth select`

## Arguments

| Long Name                          | Short Name | Required? | Description                                              | Default value | Valid values                                                                             |
|------------------------------------|------------|-----------|----------------------------------------------------------|---------------|------------------------------------------------------------------------------------------|
| `name`                             | `n`        | Y         |                                                          | -             | String                                                                                   |
| `plural`                           | `p`        | N         |                                                          | -             | String                                                                                   |
| `schemaName`                       | `sn`       | N         |                                                          | -             | String                                                                                   |
| `description`                      | `d`        | N         |                                                          | -             | String                                                                                   |
| `ownership`                        | `o`        | N         |                                                          | `UserOwned`   | None, UserOwned, TeamOwned, BusinessOwned, OrganizationOwned, BusinessParented, Filtered |
| `isActivity`                       | `act`      | N         |                                                          | `False`       | true, false                                                                              |
| `audit`                            | `a`        | N         |                                                          | `True`        | true, false                                                                              |
| `primaryAttributeName`             | `pan`      | N         |                                                          | -             | String                                                                                   |
| `primaryAttributeSchemaName`       | `pas`      | N         |                                                          | -             | String                                                                                   |
| `primaryAttributeDescription`      | `pad`      | N         |                                                          | -             | String                                                                                   |
| `primaryAttributeAutoNumberFormat` | `paan`     | N         |                                                          | -             | String                                                                                   |
| `primaryAttributeRequiredLevel`    | `par`      | N         |                                                          | -             | Nullable`1                                                                               |
| `primaryAttributeMaxLength`        | `palen`    | N         |                                                          | -             | Nullable`1                                                                               |
| `solution`                         | `s`        | N         | The name of the solution where the table will be created | -             | String                                                                                   |
