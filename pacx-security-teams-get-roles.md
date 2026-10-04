List the security roles assigned to a team.

## Aliases

```Console
pacx security team get roles
pacx security teams get-roles
pacx security team get-roles
pacx security teams getRoles
pacx security team getRoles
```

## Usage

```Powershell
pacx security teams get roles --team "Sales"
```

```Powershell
pacx security team get-roles -t 00000000-0000-0000-0000-000000000001
```

## Arguments

| Long Name | Short Name | Required? | Description                                                            | Default value | Valid values |
|-----------|------------|-----------|------------------------------------------------------------------------|---------------|--------------|
| `team`    | `t`        | Y         | Required team GUID or exact name. Use a GUID when names are ambiguous. | -             | String       |
