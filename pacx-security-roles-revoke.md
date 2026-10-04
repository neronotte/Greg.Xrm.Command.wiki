Revoke a direct security role assignment from a user, a team, or both, skipping absent assignments.

## Aliases

```Console
pacx security roles remove
pacx security roles disassociate
pacx security role revoke
pacx security role remove
pacx security role disassociate
```

## Usage

Revoke a direct role assignment. Absent assignments are left unchanged; roles inherited through team membership are not revoked.

```Powershell
pacx security roles revoke --role "Salesperson" --user john.doe@contoso.com
```

When record ownership across business units is enabled, --businessunit is required. Otherwise it is ignored and each recipient's business unit is used.

```Powershell
pacx security roles revoke -r "Salesperson" -u john.doe@contoso.com -t "Sales" -bu "Europe"
```

## Arguments

| Long Name      | Short Name | Required? | Description                                                                                                           | Default value | Valid values |
|----------------|------------|-----------|-----------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `role`         | `r`        | Y         | Exact security role name or GUID of the role in the selected business unit.                                           | -             | String       |
| `user`         | `u`        | N         | User GUID, domain name or primary email. Specify --user, --team, or both.                                             | -             | String       |
| `team`         | `t`        | N         | Team GUID or exact name. Specify --user, --team, or both.                                                             | -             | String       |
| `businessunit` | `bu`       | N         | Business unit GUID or exact name. Required when record ownership across business units is enabled; ignored otherwise. | -             | String       |
