Updates the metadata of an existing table.

## Usage

Update only the specified properties; omitted options are left unchanged. A boolean option without a value means true; use false to disable a setting where supported.

```PowerShell
pacx table update --schemaName new_contract --audit true --notes true
```

```PowerShell
pacx table update --schemaName new_contract --color "#336699" --quickCreate false --primaryImage new_picture
```

Notes, feedback, activities, email, connections, queues and change tracking cannot be disabled once enabled. Changes are not published automatically. Updating the primary image and table together requires two requests and may partially succeed.

## Arguments

| Long Name               | Short Name   | Required? | Description                                                                                                                                                             | Default value | Valid values |
|-------------------------|--------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `schemaName`            | `sn`         | Y         | The logical name of the table to update.                                                                                                                                | -             | String       |
| `name`                  | `n`          | N         | The display name of the table.                                                                                                                                          | -             | String       |
| `plural`                | `p`          | N         | The plural display name of the table.                                                                                                                                   | -             | String       |
| `feedback`              | `fb`         | N         | Indicates whether user can provide feedbacks to records in this table or not. It can only be set.                                                                       | `False`       | Boolean      |
| `notes`                 | `notes`      | N         | Indicates whether user can add notes and attachments to the current table or not. It can only be set.                                                                   | `False`       | Boolean      |
| `audit`                 | `a`          | N         | Indicates whether audit is enabled or not.                                                                                                                              | `True`        | Boolean      |
| `changeTracking`        | `ct`         | N         | Indicates whether change tracking is enabled or not.                                                                                                                    | -             | Boolean      |
| `quickCreate`           | `qc`         | N         | Indicates whether quick create form is enabled or not.                                                                                                                  | `False`       | Boolean      |
| `hasEmail`              | `email`      | N         | Rows in this table can have email addresses (for example, info@contoso.com.). If the table didn’t have an email column, one will be added. This option can only be set. | `False`       | Boolean      |
| `color`                 | `color`      | N         | Table color as a hexadecimal code, for example #336699.                                                                                                                 | -             | String       |
| `primaryImage`          | `image`      | N         | Logical name of an existing image column to use as the primary image.                                                                                                   | -             | String       |
| `duplicateDetection`    | `dd`         | N         | Enable or disable duplicate detection for the table.                                                                                                                    | -             | Boolean      |
| `customHelp`            | `help`       | N         | Enable or disable custom help for the table.                                                                                                                            | -             | Boolean      |
| `helpUrl`               | `url`        | N         | URL for custom help.                                                                                                                                                    | -             | String       |
| `retention`             | `ret`        | N         | Enable or disable long-term retention, where supported.                                                                                                                 | -             | Boolean      |
| `activities`            | `activities` | N         | Enable activities for the table. This cannot be disabled once enabled.                                                                                                  | -             | Boolean      |
| `mailMerge`             | `mm`         | N         | Enable or disable mail merge.                                                                                                                                           | -             | Boolean      |
| `documentManagement`    | `dm`         | N         | Enable or disable SharePoint document management for the table.                                                                                                         | -             | Boolean      |
| `connections`           | `conn`       | N         | Enable connections. This cannot be disabled once enabled.                                                                                                               | -             | Boolean      |
| `accessTeams`           | `at`         | N         | Enable or disable access teams.                                                                                                                                         | -             | Boolean      |
| `offline`               | `off`        | N         | Enable or disable availability offline.                                                                                                                                 | -             | Boolean      |
| `queue`                 | `queue`      | N         | Enable queues for the table. This cannot be disabled once enabled.                                                                                                      | -             | Boolean      |
| `autoRouteToOwnerQueue` | `route`      | N         | Automatically route new or assigned rows to the owner's default queue.                                                                                                  | -             | Boolean      |
| `solution`              | `s`          | N         | Unmanaged solution unique name. If omitted, the current update behavior is used.                                                                                        | -             | String       |
