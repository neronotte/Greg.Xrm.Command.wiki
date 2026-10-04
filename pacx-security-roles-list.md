List the security roles defined in the environment (one row per role, business unit copies are excluded).

## Aliases

```Console
pacx security role list
```

## Usage

List all security roles defined in the environment. Dataverse creates a copy of each role for every business unit: only the root role is shown.

```Powershell
pacx security roles list
```

List only the unmanaged roles (roles created or customized in this environment, or imported via unmanaged solutions), excluding the ones coming from managed solutions:

```Powershell
pacx security roles list --unmanaged-only
```

```Powershell
pacx security roles list -um
```

List only the roles whose name contains a given text (case insensitive):

```Powershell
pacx security roles list --name sales
```

```Powershell
pacx security roles list -n "sales" -um
```

## Arguments

| Long Name        | Short Name | Required? | Description                                                                   | Default value | Valid values |
|------------------|------------|-----------|-------------------------------------------------------------------------------|---------------|--------------|
| `name`           | `n`        | N         | If specified, only the roles whose name contains the given text are returned. | -             | String       |
| `unmanaged-only` | `um`       | N         | If specified, only unmanaged roles are returned.                              | `False`       | true, false  |
