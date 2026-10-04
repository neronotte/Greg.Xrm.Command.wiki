Show a user's business unit, direct and inherited roles, teams and their roles as a tree or JSON.

## Aliases

```Console
pacx users profile
pacx security user profile
pacx security users profile
```

## Usage

```Powershell
pacx user profile
```

```Powershell
pacx user profile --user john.doe@contoso.com --format Tree
```

```Powershell
pacx user profile -u john.doe@contoso.com -f Json --nologo
```

The user's Roles section contains only directly assigned roles. Team roles appear under their respective membership teams, including teams with no roles. Microsoft Entra group-team membership reflects Dataverse synchronization; users who have never accessed the environment may have incomplete membership information.

## Arguments

| Long Name | Short Name | Required? | Description                                                                           | Default value | Valid values |
|-----------|------------|-----------|---------------------------------------------------------------------------------------|---------------|--------------|
| `user`    | `u`        | N         | User GUID, domain name or primary email. If omitted, uses the current connected user. | -             | String       |
| `format`  | `f`        | N         | Tree or Json. Defaults to Tree. Use --nologo for JSON pipelines.                      | `Tree`        | Tree, Json   |
