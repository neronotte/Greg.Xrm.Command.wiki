List the roles assigned to a user directly and through teams. Equivalent to security roles get-by-user.

## Aliases

```Console
pacx user getRoles
pacx user roles
pacx users get-roles
pacx user get-roles
pacx users getRole
pacx user getRole
pacx users get-role
pacx user get-role
pacx security users getRoles
pacx security user getRoles
pacx security users get-roles
pacx security user get-roles
pacx security users getRole
pacx security user getRole
pacx security users get-role
pacx security user get-role
```

## Usage

Equivalent to pacx security roles get-by-user: list roles assigned directly and inherited through team membership, with their assignment sources.

Show the roles of the current connected user:

```Powershell
pacx users getRoles
```

Select a user by GUID, domain name or primary email:

```Powershell
pacx user get-roles --user john.doe@contoso.com
```

```Powershell
pacx security users get-roles -u john.doe@contoso.com
```

Microsoft Entra group-team membership is synchronized when the user accesses the environment, so inherited roles may not be listed for users who have never logged in.

## Arguments

| Long Name | Short Name | Required? | Description                                                                                                                                            | Default value | Valid values |
|-----------|------------|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `user`    | `u`        | N         | The user to inspect: system user id, domain name or primary email. If omitted, the current user (the one used by the active connection) is considered. | -             | String       |
