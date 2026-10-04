Remove a privilege from a security role. Equivalent to set-privilege with --level null.

## Aliases

```Console
pacx security role clear-privilege
pacx security roles clearPrivilege
pacx security role clearPrivilege
```

## Usage

Remove a privilege by its technical name:

```Powershell
pacx security roles clear-privilege -r "Salesperson" -n prvWriteAccount
```

Remove a table privilege:

```Powershell
pacx security roles clear-privilege -r "Salesperson" -t Account -p Write
```

## Arguments

| Long Name   | Short Name | Required? | Description                                                                                    | Default value | Valid values |
|-------------|------------|-----------|------------------------------------------------------------------------------------------------|---------------|--------------|
| `role`      | `r`        | Y         | Exact root role name or role GUID. Use a GUID when the name is ambiguous.                      | -             | String       |
| `name`      | `n`        | N         | Technical privilege name, for example prvWriteAccount. Alternative to --table and --privilege. | -             | String       |
| `table`     | `t`        | N         | Table name used to build the privilege name, for example Account. Requires --privilege.        | -             | String       |
| `privilege` | `p`        | N         | Privilege action, for example Write. Requires --table.                                         | -             | String       |
