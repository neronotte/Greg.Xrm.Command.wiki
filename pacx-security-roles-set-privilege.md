Set or remove a privilege on a security role, validating its supported access levels.

## Aliases

```Console
pacx security role set-privilege
pacx security role setPrivilege
pacx security roles setPrivilege
```

## Usage

Only unmanaged security roles can be modified. Managed roles are rejected, including when removing a privilege.

### Privilege levels

Pass --level (or -l) followed by a number from 0 to 4 or one of the accepted names below. Names are case-insensitive; surrounding whitespace is ignored.

| Number | Level         | Accepted names       | Access scope                                                           |
|--------|---------------|----------------------|------------------------------------------------------------------------|
| 0      | None (remove) | null or ""           | Remove the privilege from the role.                                    |
| 1      | Basic         | Basic, User          | User-level access, including records owned by the user or their teams. |
| 2      | Local         | Local, BusinessUnit  | Access within the user's business unit.                                |
| 3      | Deep          | Deep, ParentChild    | Access within the user's business unit and its child business units.   |
| 4      | Global        | Global, Organization | Access throughout the organization.                                    |

Not every level is available for every privilege. The command checks the specific privilege in Dataverse and rejects unsupported levels before making changes. Values outside 0-4, including 5, are not accepted. These numbers follow RoleEditor levels, not the underlying SDK enum values.

The --level option must be provided. Use -l 0, -l null or -l "" to remove a privilege; omitting --level is an error. If your shell does not forward empty arguments, prefer -l 0 or -l null. You can also use security roles clear-privilege without a level option.

Set a privilege by its technical name:

```Powershell
pacx security roles set-privilege -r "Salesperson" -n prvWriteAccount -l Basic
```

Set a table privilege:

```Powershell
pacx security roles set-privilege -r "Salesperson" -t Account -p Write -l Organization
```

Set Local (BusinessUnit) access using its numeric level:

```Powershell
pacx security roles set-privilege -r "Salesperson" -t Account -p Write -l 2
```

Remove a privilege:

```Powershell
pacx security roles set-privilege -r "Salesperson" -n prvWriteAccount -l null
```

Remove a privilege using numeric level 0:

```Powershell
pacx security roles set-privilege -r "Salesperson" -n prvWriteAccount -l 0
```

## Arguments

| Long Name   | Short Name | Required? | Description                                                                                                                               | Default value | Valid values |
|-------------|------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `role`      | `r`        | Y         | Exact root role name or role GUID. Use a GUID when the name is ambiguous.                                                                 | -             | String       |
| `level`     | `l`        | N         | Required: 1/Basic/User, 2/Local/BusinessUnit, 3/Deep/ParentChild, 4/Global/Organization. 0, an empty value or null removes the privilege. | -             | String       |
| `name`      | `n`        | N         | Technical privilege name, for example prvWriteAccount. Alternative to --table and --privilege.                                            | -             | String       |
| `table`     | `t`        | N         | Table name used to build the privilege name, for example Account. Requires --privilege.                                                   | -             | String       |
| `privilege` | `p`        | N         | Privilege action, for example Write. Requires --table.                                                                                    | -             | String       |
