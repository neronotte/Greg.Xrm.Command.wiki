Check the privileges a user has on a table or on a specific record.

## Aliases

```Console
pacx security checkPrivilege
pacx security users check-privilege
pacx security users checkPrivilege
pacx security users check-access
pacx security users checkAccess
```

## Usage

Check the privileges the current user (the one used by the active connection) has on a table:

```Powershell
pacx security check-privilege --table account
```

Check the privileges a user has on a table (table-level check, no record specified). For each privilege the widest depth granted by the user's roles (directly or through teams) is shown:

```Powershell
pacx security check-privilege --user 00000000-0000-0000-0000-000000000000 --table account
```

When record ownership across business units is enabled, table-level checks report the widest depth separately for each business unit, showing its name and GUID. Otherwise a single widest depth is reported for each privilege. Record-level checks are unchanged.

Check the access rights a user has on a specific record (Create, Read, Write, Delete, Append, Append To, Assign, Share). The user can be identified by id, domain name or primary email:

```Powershell
pacx security check-privilege -u john.doe@contoso.com -t account -id 11111111-1111-1111-1111-111111111111
```

Record-level checks also take into account ownership, shared access and team membership, so they can differ from the table-level result.

## Arguments

| Long Name | Short Name | Required? | Description                                                                                                                                            | Default value | Valid values |
|-----------|------------|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `table`   | `t`        | Y         | The logical name of the Dataverse table to inspect.                                                                                                    | -             | String       |
| `user`    | `u`        | N         | The user to inspect: system user id, domain name or primary email. If omitted, the current user (the one used by the active connection) is considered. | -             | String       |
| `id`      | `id`       | N         | Optional record id. If omitted, table-level privileges are returned.                                                                                   | -             | String       |
