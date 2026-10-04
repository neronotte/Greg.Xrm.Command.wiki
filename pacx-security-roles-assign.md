Assign a security role directly to a user, a team, or both, skipping existing assignments.

## Aliases

```Console
pacx security roles add
pacx security roles associate
pacx security role assign
pacx security role add
pacx security role associate
```

## Usage

Assign a role directly to a user or team. Existing direct assignments are left unchanged; inherited team roles are not modified.

```Powershell
pacx security roles assign --role "Salesperson" --user john.doe@contoso.com
```

When record ownership across business units is enabled, --businessunit is required. Otherwise it is ignored and each recipient's business unit is used.

```Powershell
pacx security roles assign -r "Salesperson" -u john.doe@contoso.com -t "Sales" -bu "Europe"
```

## Arguments

| Long Name      | Short Name | Required? | Description                                                                                                           | Default value | Valid values |
|----------------|------------|-----------|-----------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `role`         | `r`        | Y         | Exact security role name or GUID of the role in the selected business unit.                                           | -             | String       |
| `user`         | `u`        | N         | User GUID, domain name or primary email. Specify --user, --team, or both.                                             | -             | String       |
| `team`         | `t`        | N         | Team GUID or exact name. Specify --user, --team, or both.                                                             | -             | String       |
| `businessunit` | `bu`       | N         | Business unit GUID or exact name. Required when record ownership across business units is enabled; ignored otherwise. | -             | String       |
