# pacx solution create

Creates a new unmanaged solution in the current Dataverse environment,
creating also the publisher [if needed].

## Arguments

| Long Name                | Short Name | Required? | Description                                                                                                              | Default value | Valid values |
|--------------------------|------------|-----------|--------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| name                     | n          | Yes       | The display name of the solution to create                                                                               | -             | String       |
| uniqueName               | un         |           | The unique name of the solution to create. If not specified, is deducted from the display name                           | -             | String       |
| publisherUniqueName      | pun        |           | The unique name of the publisher to create. If not specified, is deducted from the friendly name or customization prefix | -             | String       |
| publisherFriendlyName    | puf        |           | The friendly name of the publisher to create. If not specified, is deducted from the unique name or customization prefix | -             | String       |
| publisherPrefix          | pp         |           | The customization prefix of the publisher to create. If not specified, is deducted from the unique name.                 | -             | String       |
| publisherOptionSetPrefix | pop        |           | The option set prefix of the publisher to create (5 digit number).                                                       | -             | Nullable`1   |
