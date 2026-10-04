List teams, optionally filtered by team type and name.

## Aliases

```Console
pacx security team list
```

## Usage

```Powershell
pacx security teams list
```

```Powershell
pacx security teams list --type Owner --name Sales
```

Types: Owner (0), Access (1), SecurityGroup (2), Microsoft365Group (3). Omit --type to include every type.

## Arguments

| Long Name | Short Name | Required? | Description                                                                                        | Default value | Valid values                                    |
|-----------|------------|-----------|----------------------------------------------------------------------------------------------------|---------------|-------------------------------------------------|
| `type`    | `t`        | N         | Owner (0), Access (1), SecurityGroup (2) or Microsoft365Group (3). If omitted, includes all types. | -             | Owner, Access, SecurityGroup, Microsoft365Group |
| `name`    | `n`        | N         | Optional case-insensitive name-contains filter.                                                    | -             | String                                          |
