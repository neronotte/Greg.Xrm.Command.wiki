Updates the metadata of an existing table.

## Arguments

| Long Name        | Short Name | Required? | Description                                                                                                                                                             | Default value | Valid values |
|------------------|------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `schemaName`     | `sn`       | Y         | The schema name of the table to delete                                                                                                                                  | -             | String       |
| `name`           | `n`        | Y         | The display name of the table to be created.                                                                                                                            | -             | String       |
| `plural`         | `p`        | N         | The collection name of the table to be created.                                                                                                                         | -             | String       |
| `feedback`       | `fb`       | N         | Indicates whether user can provide feedbacks to records in this table or not. It can only be set.                                                                       | `False`       | Boolean      |
| `notes`          | `notes`    | N         | Indicates whether user can add notes and attachments to the current table or not. It can only be set.                                                                   | `False`       | Boolean      |
| `audit`          | `a`        | N         | Indicates whether audit is enabled or not.                                                                                                                              | `True`        | Boolean      |
| `changeTracking` | `ct`       | N         | Indicates whether change tracking is enabled or not.                                                                                                                    | -             | Boolean      |
| `quickCreate`    | `qc`       | N         | Indicates whether quick create form is enabled or not.                                                                                                                  | `False`       | Boolean      |
| `hasEmail`       | `email`    | N         | Rows in this table can have email addresses (for example, info@contoso.com.). If the table didn’t have an email column, one will be added. This option can only be set. | `False`       | Boolean      |
