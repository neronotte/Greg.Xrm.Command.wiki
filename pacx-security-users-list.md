List the users defined in the environment, optionally filtered by id or by (partial) first name, last name or domain name.

## Aliases

```Console
pacx security user list
```

## Usage

List all the enabled users defined in the environment (disabled users and application users are excluded by default):

```Powershell
pacx security user list
```

List the users whose first name, last name or domain name contains a given text (case insensitive):

```Powershell
pacx security user list -n mario
```

Retrieve a user by id (the user is returned even if disabled or if it's an application user):

```Powershell
pacx security user list --name 3f2504e0-4f89-11d3-9a0c-0305e82c3301
```

Include disabled users and application users, returning at most 50 rows:

```Powershell
pacx security user list --include-disabled --include-app-users --top 50
```

```Powershell
pacx security user list -d -app -t 50
```

## Arguments

| Long Name           | Short Name | Required? | Description                                                                                                                                                                                 | Default value | Valid values |
|---------------------|------------|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `name`              | `n`        | N         | Optional filter. If it's a GUID, returns the user with that id (other filters are ignored); otherwise returns the users whose first name, last name or domain name contains the given text. | -             | String       |
| `include-disabled`  | `d`        | N         | If specified, disabled users (including SYSTEM and INTEGRATION) are returned too.                                                                                                           | `False`       | true, false  |
| `include-app-users` | `app`      | N         | If specified, application users (service principals) are returned too.                                                                                                                      | `False`       | true, false  |
| `top`               | `t`        | N         | If specified, limits the number of returned users.                                                                                                                                          | -             | Int32        |
