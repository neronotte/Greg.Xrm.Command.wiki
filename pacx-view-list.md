List all the views available for a given Dataverse table

## Arguments

| Long Name | Short Name | Required? | Description                                | Default value | Valid values                |
|-----------|------------|-----------|--------------------------------------------|---------------|-----------------------------|
| `table`   | `t`        | Y         | The table name for which to list the views | -             | String                      |
| `type`    | `q`        | N         | The type of query to list.                 | `SavedQuery`  | SavedQuery, UserQuery, Both |
