Delete an unmanaged security role. Managed roles cannot be deleted.

## Aliases

```Console
pacx role delete
pacx security roles delete
pacx security role delete
```

## Usage

Delete an unmanaged role by its exact root role name:

```Powershell
pacx roles delete --role "Salesperson - Copy"
```

Use a GUID to select an exact role when names are ambiguous:

```Powershell
pacx roles delete -r 00000000-0000-0000-0000-000000000001
```

Only unmanaged roles can be deleted. Deletion is immediate, without a confirmation prompt, and can remove access granted to users and teams. Dataverse enforces dependencies and restrictions; the command does not remove dependencies automatically.

## Arguments

| Long Name | Short Name | Required? | Description                                                                      | Default value | Valid values |
|-----------|------------|-----------|----------------------------------------------------------------------------------|---------------|--------------|
| `role`    | `r`        | Y         | Exact root role name or role GUID. Only unmanaged security roles can be deleted. | -             | String       |
