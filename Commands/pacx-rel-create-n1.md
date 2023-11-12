# pacx rel create n1

Creates a new N-1 relationship

## Arguments

| Long Name         | Short Name | Required? | Description                                                                                                                                                                   | Default value | Valid values                                           |
|-------------------|------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------------------------------------------------|
| child             | c          | Yes       | The child table (N side of the relationship)                                                                                                                                  | -             | String                                                 |
| parent            | p          | Yes       | The parent table (1 side of the relationship)                                                                                                                                 | -             | String                                                 |
| relName           | rn         |           | The name of the relationship. If not provided, the relationship name will be created
concatenating the names of the child and the parent table, with a suffix (if specified). | -             | String                                                 |
| relNameSuffix     | suff       |           | The suffix to append to the relationship name. If not provided, the relationship name will contain only
the concatenated names of the child and the parent table.             | -             | String                                                 |
| cascadeAssign     | caass      |           | The behavior to apply to child records when the parent record is assigned to another owner
(values: Cascade, Active, UserOwned, NoCascade)                                    | NoCascade     | NoCascade
Cascade
Active
UserOwned
RemoveLink
Restrict |
| cascadeArchive    | caarc      |           | The behavior to apply to child records when the parent record is archived
(not available via UI)                                                                              | NoCascade     | NoCascade
Cascade
Active
UserOwned
RemoveLink
Restrict |
| cascadeShare      | cas        |           | The behavior to apply to child records when the parent record is shared
(values: Cascade, Active, UserOwned, NoCascade)                                                       | NoCascade     | NoCascade
Cascade
Active
UserOwned
RemoveLink
Restrict |
| cascadeUnshare    | cau        |           | The behavior to apply to child records when the parent record is unshared
(values: Cascade, Active, UserOwned, NoCascade)                                                     | NoCascade     | NoCascade
Cascade
Active
UserOwned
RemoveLink
Restrict |
| cascadeDelete     | cad        |           | The behavior to apply when the parent record is deleted
(values: Restrict, RemoveLink)                                                                                        | Restrict      | NoCascade
Cascade
Active
UserOwned
RemoveLink
Restrict |
| cascadeMerge      | cam        |           | The behavior to apply to child records when the parent record is merged to another one
(not available via UI)                                                                 | NoCascade     | NoCascade
Cascade
Active
UserOwned
RemoveLink
Restrict |
| cascadeReparent   | car        |           | The behavior to apply to child records when the parent record is reparented
(values: Cascade, Active, UserOwned, NoCascade)                                                   | NoCascade     | NoCascade
Cascade
Active
UserOwned
RemoveLink
Restrict |
| menuBehavior      | m          |           | Indicates                                                                                                                                                                     | DoNotDisplay  | UseCollectionName
UseLabel
DoNotDisplay                |
| menuLabel         | ml         |           | Associated menu label. To be specified only if the menuBehavior arg is set to UseLabel                                                                                        | -             | String                                                 |
| menuGroup         | mg         |           | Associated menu group. To be specified only if the menuBehavior arg is set to UseLabel or UseCollectionName                                                                   | Details       | Details
Sales
Service
Marketing                        |
| menuOrder         | mo         |           | Associated menu order. To be specified only if the menuBehavior arg is set to UseLabel or UseCollectionName                                                                   | 10000         | Int32                                                  |
| lookupDisplayName | ldn        |           | The display name of the lookup attribute. If not specified, the display name of the parent table is taken as default.                                                         | -             | String                                                 |
| lookupSchemaName  | lsn        |           | The schema name of the lookup attribute. If not specified, the                                                                                                                | -             | String                                                 |
| requiredLevel     | r          |           | The required level of the lookup attribute.                                                                                                                                   | -             | None
SystemRequired
ApplicationRequired
Recommended    |
| solution          | s          |           | The name of the unmanaged solution to which you want to add this attribute.                                                                                                   | -             | String                                                 |
