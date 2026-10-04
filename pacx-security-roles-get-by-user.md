List the roles assigned to a user directly and through teams.

## Aliases

```Console
pacx security role get-by-user
pacx security roles getByUser
pacx security role getByUser
```

## Usage

Show all the roles of the current user (the one used by the active connection):

```Powershell
pacx security roles get-by-user
```

Show all the roles of a specific user, both the ones assigned directly and the ones inherited through team membership. The user can be identified by id, domain name or primary email:

```Powershell
pacx security roles get-by-user --user 00000000-0000-0000-0000-000000000000
```

```Powershell
pacx security roles get-by-user -u john.doe@contoso.com
```

The output reports, for each role, whether it comes from a direct assignment (Direct) or from a team (Team). Useful to understand why a user has a given permission.

Note: membership of Microsoft Entra ID group teams is synchronized only when the user accesses the environment, so roles inherited from those teams may not be listed for users that never logged in.

## Arguments

| Long Name | Short Name | Required? | Description                                                                                                                                            | Default value | Valid values |
|-----------|------------|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `user`    | `u`        | N         | The user to inspect: system user id, domain name or primary email. If omitted, the current user (the one used by the active connection) is considered. | -             | String       |
